# Designing BookMyShow

## Understanding the Problem

### 🎬 What is BookMyShow?

BookMyShow is a movie ticket booking platform. A user picks a city, browses movies playing in that city, picks a theatre and showtime, selects seats from the screen's seat layout, pays, and receives a confirmed booking. Behind the scenes, the system must guarantee that two people can never be issued the same seat for the same show.

### Requirements

That's the prompt you'd get in an interview:

> "Design a movie ticket booking system like BookMyShow, where a user can browse movies by city, pick a show, select seats, and pay to confirm a booking."

Same as the locker problem — not enough to start coding. Spend a few minutes narrowing scope before touching a class diagram.

## Clarifying Questions

Structure the questions the same way: core operations, what can go wrong, scope boundary, and future extension points.

**You:** "Is the catalog — movies, theatres, screens, shows — already populated, or do we need to design the admin/ingestion side too?"
**Interviewer:** "Assume the catalog already exists. Movies, theatres, screens, and shows are set up by some back-office system. You're designing the customer-facing booking flow: browse → select → pay → confirm."

Good, that cuts out a whole CMS-shaped subsystem.

**You:** "Walk me through the browsing flow. Does a user search globally, or is everything scoped to a city?"
**Interviewer:** "Scoped to a city. A user picks a city, sees movies playing in that city, picks one, and sees theatres + showtimes for it."

So the hierarchy is City → Theatre → Screen → Show → Movie, and City is really just a filter, not something with its own behavior.

**You:** "For seat selection — can a user pick specific seats, or do we auto-assign? And what happens if two users try to grab the same seat at the same time?"
**Interviewer:** "Users pick specific seats. And yes — that's the interesting part. If two people select seat A12 for the same show at the same time, only one should be able to complete the booking. The other should be told the seat is no longer available."

This is the crux of the whole design — same role as "what happens on an invalid access token" in the locker problem. We need a way to temporarily claim seats before payment completes.

**You:** "So there's a window between 'seat selected' and 'payment confirmed.' Should the seat be held during that window, and if so, for how long?"
**Interviewer:** "Yes. Hold the seats for 5 minutes once selected. If payment doesn't complete in that window, release them back to the pool."

Good — that's a TTL-based hold, structurally identical to the locker's access-token expiry, just applied before booking instead of after.

**You:** "Are seats priced differently — like silver/gold/platinum — or is every seat in a show the same price?"
**Interviewer:** "Different categories, different prices. Assume price-per-category is fixed for a show; dynamic/surge pricing is out of scope."

**You:** "What does a successful booking give the user back? Do we handle notification — SMS, email, e-ticket rendering?"
**Interviewer:** "Return a confirmed Booking with a booking ID and the seats/amount. How it's delivered to the user — email, SMS, PDF — is someone else's problem."

Same clean boundary as the locker's "return the code, notification is downstream."

**You:** "What about cancellations and refunds?"
**Interviewer:** "Out of scope for the core design. You can mention how you'd extend for it."

**You:** "Last one — what happens if a payment fails after we've held the seats?"
**Interviewer:** "Release the hold immediately so someone else can book those seats. Don't make them wait for the 5-minute timeout."

Straightforward — failure is an explicit release, not just a passive expiry.

## Final Requirements

```
Requirements:
1. User browses movies playing in a given city
2. User selects a movie and sees available shows (theatre + screen + time)
3. User selects a show and sees the seat layout with availability and category-based pricing
4. User selects one or more seats
   - System places a temporary hold on those seats for 5 minutes
   - If any selected seat is already held or booked, reject the selection for that seat
5. User pays for the held seats
   - On successful payment, the hold converts into a confirmed Booking
   - On failed payment, the hold is released immediately
6. Unconfirmed holds automatically expire after 5 minutes and release the seats
7. A confirmed Booking has a unique booking ID, the seats, the show, and the total amount

Out of scope:
- Catalog management (adding movies/theatres/screens/shows)
- Notification delivery (email/SMS/e-ticket rendering)
- Cancellations and refunds
- Dynamic/surge pricing
- UI/rendering layer
- Payment gateway internals (assume a PaymentService that returns success/failure)
```

Same as the locker doc — call out what you're explicitly punting on (cancellations, dynamic pricing). It shows scoping discipline, not a gap in your knowledge.

## Core Entities and Relationships

Walk the nouns in the requirements and ask which ones actually need to be classes.

**Movie** — Real entity. Catalog data: name, duration, language. It doesn't do anything, it's just referenced by a Show.

**City** — Looks like it deserves an entity at first, since the whole flow is scoped by it. But City has no behavior and no state of its own — it's a value used to filter theatres and movies. It's an enum, not an entity, same way `Size` was an enum for the locker rather than a class.

**Theatre** — Real entity. A physical venue with an address and a list of screens.

**Screen** — Real entity. A physical room inside a theatre with a fixed seat layout.

**Seat** — Real entity, but notice its scope: a Seat is a *physical* fixture of a Screen (row, number, category). It exists independent of any show and is reused by every show that plays on that screen. This matters a lot for where we track "is this seat booked" — more on that below.

**Show** — Real entity. A specific movie playing on a specific screen at a specific time. This is where seat *availability* lives, not on Seat itself — a seat is free for the 3pm show and booked for the 6pm show on the same screen. Availability is a relationship between a Seat and a Show, not a property of the Seat.

**SeatLock** — This is the one people skip and then regret. It's tempting to just mark a seat "booked" the moment a user selects it. But we established a hold-then-confirm flow with a 5-minute TTL and an explicit release-on-failure path. That's a bearer-of-a-temporary-claim concept, structurally identical to the locker's `AccessToken` — it owns an expiry timestamp and a reference to what it's holding. Worth modeling explicitly rather than bolting a `heldUntil` field onto Seat.

**Booking** — At first glance you might fold this into Show (just append seat IDs to a list, like the existing naive implementation does). But a Booking is a real business object: it has its own ID, ties together a Show, a set of Seats, a total amount, and a status. Customer support needs to look up "booking BMS-8231" independent of digging through a Show's internal seat list. It earns its own entity.

**MovieBookingSystem** (orchestrator) — Someone has to coordinate "find shows for this movie in this city," "hold these seats," "confirm payment and create a booking." That's the entry point, playing the same role `Locker` played for the locker system.

Where does "is this seat taken" live — physical or relational? This is the same fork in the road the locker doc calls out for occupancy. A Seat's *physical existence* (row, category) is intrinsic to the seat. But whether it's *occupied for a given show* is a relationship between Seat and Show, scoped to that one show — so it belongs on Show (a `bookedSeatIds` / `heldSeats` collection), not on Seat. If it lived on Seat, you'd need a separate reset per show, and a seat that's booked for the 3pm show would incorrectly appear booked for the 6pm show too.

Final entity set:

| Entity | Responsibility |
|---|---|
| `MovieBookingSystem` | Orchestrator. Owns theatres/shows lookup, drives hold → pay → confirm flow. |
| `Movie` | Catalog metadata: name, duration, language. |
| `Theatre` | Physical venue: address, list of screens. |
| `Screen` | Physical room: fixed seat layout. |
| `Seat` | Physical seat: row, number, category. Reused across every show on that screen. |
| `Show` | A movie playing on a screen at a time. Owns per-show seat state: booked seats and active holds. |
| `SeatLock` | A temporary, expiring claim on a set of seats for one show, held during checkout. |
| `Booking` | A confirmed reservation: booking ID, show, seats, amount, status. |

## Class Design

Same method as the locker doc: for each entity, ask what it must *remember* (state) and what it must *do* (methods), tracing both back to a requirement.

### MovieBookingSystem

| Requirement | What it must track |
|---|---|
| "User browses movies playing in a given city" | Theatres grouped by city |
| "User selects a show and sees the seat layout" | Ability to look up a Show and its Screen's seats |
| "System places a temporary hold on those seats" | Active `SeatLock`s, keyed by lock ID |
| "Hold converts into a confirmed Booking" | Confirmed `Booking`s, keyed by booking ID |

```
class MovieBookingSystem:
    - theatresByCity: Map<City, Theatre[]>
    - activeLocks: Map<string, SeatLock>       // lockId -> SeatLock
    - bookings: Map<string, Booking>           // bookingId -> Booking

    + getMoviesInCity(city) -> Movie[]
    + getShows(movie, city) -> Show[]
    + holdSeats(show, seatIds) -> string | error       // returns lockId
    + confirmBooking(lockId, amount) -> Booking | error
    + releaseLock(lockId) -> void
    + expireStaleLocks() -> void
```

Why keep `activeLocks` in the orchestrator rather than on `Show`? Because a lock is a cross-cutting, time-bound object the *system* needs to sweep for expiry (same reasoning the locker doc gives for keeping the access-token map on `Locker` rather than scattering expiry checks across compartments) — but note the seats themselves still get marked held on the `Show`, for the same physical/relational reason discussed above. `SeatLock` is the bearer of the claim; `Show` is the source of truth for which seats are unavailable.

### Movie

```
class Movie:
    - movieId: string
    - name: string
    - durationMinutes: int
    - language: string

    + Movie(movieId, name, durationMinutes, language)
    + getMovieId() -> string
    + getName() -> string
```

No behavior beyond exposing its fields — it's referenced data, same role `Package` size played in the locker system before we decided size didn't even need its own class.

### Theatre / Screen / Seat

```
class Theatre:
    - theatreId: string
    - name: string
    - city: City
    - screens: Screen[]

    + Theatre(theatreId, name, city, screens)
    + getScreens() -> Screen[]

class Screen:
    - screenId: string
    - seats: Seat[]

    + Screen(screenId, seats)
    + getSeats() -> Seat[]

class Seat:
    - seatId: string
    - row: int
    - category: SeatCategory

    + Seat(seatId, row, category)
    + getCategory() -> SeatCategory
```

All three are plain data holders. They describe the physical venue and never change once set up — no requirement asks them to track occupancy, because occupancy is scoped per-show, which is why it lives on `Show` instead.

### Show

| Requirement | What Show must track |
|---|---|
| "User selects a show and sees the seat layout with availability" | Reference to its `Screen` (for the full seat list), plus which seats are booked or held |
| "System places a temporary hold... reject if already held or booked" | `bookedSeatIds` and `heldSeatIds` |

```
class Show:
    - showId: string
    - movie: Movie
    - screen: Screen
    - startTime: timestamp
    - bookedSeatIds: Set<string>
    - heldSeatIds: Set<string>

    + Show(showId, movie, screen, startTime)
    + isSeatAvailable(seatId) -> boolean
    + holdSeats(seatIds) -> void
    + releaseHeldSeats(seatIds) -> void
    + confirmSeats(seatIds) -> void          // moves seats from held -> booked
    + getPriceForSeat(seatId) -> decimal
```

`isSeatAvailable` checks both `bookedSeatIds` and `heldSeatIds` — a seat that's merely on hold must be just as unavailable to a second user as one that's fully booked. This is the direct analog of the locker's "occupied" flag, just scoped per-show instead of being permanent on the compartment.

### SeatLock

| Requirement | What SeatLock must track |
|---|---|
| "Temporary hold on those seats for 5 minutes" | Expiry timestamp |
| "Hold converts into a confirmed Booking" | Reference to the Show and the specific seat IDs it's holding |

```
class SeatLock:
    - lockId: string
    - show: Show
    - seatIds: string[]
    - expiresAt: timestamp

    + SeatLock(lockId, show, seatIds, expiresAt)
    + isExpired() -> boolean
    + getShow() -> Show
    + getSeatIds() -> string[]
```

This is the `AccessToken` of this design — it owns its own expiry logic (`isExpired()`) rather than making the orchestrator recompute `now() >= expiresAt` inline everywhere.

### Booking

| Requirement | What Booking must track |
|---|---|
| "Confirmed Booking has a unique booking ID, the seats, the show, and the total amount" | bookingId, show, seatIds, amount |

```
enum BookingStatus:
    CONFIRMED
    CANCELLED     // reserved for the extensibility discussion

class Booking:
    - bookingId: string
    - show: Show
    - seatIds: string[]
    - amount: decimal
    - status: BookingStatus

    + Booking(bookingId, show, seatIds, amount)
    + getBookingId() -> string
    + getStatus() -> BookingStatus
```

### Enums

```
enum SeatCategory:
    SILVER
    GOLD
    PLATINUM

enum City:
    BANGALORE
    DELHI
    MUMBAI
```

### Final Class Design

```
class MovieBookingSystem:
    - theatresByCity: Map<City, Theatre[]>
    - activeLocks: Map<string, SeatLock>
    - bookings: Map<string, Booking>

    + getMoviesInCity(city) -> Movie[]
    + getShows(movie, city) -> Show[]
    + holdSeats(show, seatIds) -> string | error
    + confirmBooking(lockId, amount) -> Booking | error
    + releaseLock(lockId) -> void
    + expireStaleLocks() -> void

class Show:
    - showId: string
    - movie: Movie
    - screen: Screen
    - startTime: timestamp
    - bookedSeatIds: Set<string>
    - heldSeatIds: Set<string>

    + isSeatAvailable(seatId) -> boolean
    + holdSeats(seatIds) -> void
    + releaseHeldSeats(seatIds) -> void
    + confirmSeats(seatIds) -> void
    + getPriceForSeat(seatId) -> decimal

class SeatLock:
    - lockId: string
    - show: Show
    - seatIds: string[]
    - expiresAt: timestamp

    + isExpired() -> boolean
    + getShow() -> Show
    + getSeatIds() -> string[]

class Booking:
    - bookingId: string
    - show: Show
    - seatIds: string[]
    - amount: decimal
    - status: BookingStatus

    + getBookingId() -> string
    + getStatus() -> BookingStatus

class Movie / Theatre / Screen / Seat   // plain data holders, see above

enum SeatCategory: SILVER, GOLD, PLATINUM
enum BookingStatus: CONFIRMED, CANCELLED
enum City: BANGALORE, DELHI, MUMBAI
```

This follows Information Expert the same way the locker design does: `Show` owns seat-availability logic because it's the thing with per-show state, `SeatLock` owns expiry because it's the thing with a TTL, and `MovieBookingSystem` only orchestrates — it doesn't reach into `Show`'s internals to flip seat state directly.

## Implementation

The two methods worth walking through carefully are `holdSeats` (the allocation + concurrency-safety logic) and `confirmBooking` (validation + cleanup) — the direct analogs of `depositPackage` and `pickup` in the locker design.

### holdSeats

Core logic:
1. Check every requested seat is available on the show (not booked, not already held)
2. If all are available, mark them held on the Show and create a `SeatLock` with a 5-minute expiry
3. If any seat isn't available, reject the whole request — no partial holds

Edge cases:
- One of the requested seats is already booked or held by someone else
- Empty seat list

```
holdSeats(show, seatIds)
    if seatIds.isEmpty()
        throw Error("No seats selected")

    for seatId in seatIds
        if !show.isSeatAvailable(seatId)
            throw Error("Seat " + seatId + " is no longer available")

    show.holdSeats(seatIds)
    lockId = generateLockId()
    lock = SeatLock(lockId, show, seatIds, now() + 5.minutes())
    activeLocks[lockId] = lock

    return lockId
```

The all-or-nothing check up front matters — if we held seats one at a time, we could partially succeed on a request, then fail halfway through and need to unwind. Checking availability for the whole batch before mutating anything keeps this atomic in a single-threaded walkthrough. (In a real multi-server deployment this check-then-act needs a proper lock or a DB-level constraint — see Extensibility.)

### confirmBooking

Core logic:
1. Look up the lock by ID
2. Reject if it doesn't exist or has expired
3. Charge the amount via `PaymentService`
4. On success: move seats from held → booked on the Show, create a `Booking`, drop the lock
5. On failure: release the held seats immediately, drop the lock, surface the payment error

Edge cases:
- Lock ID doesn't exist (already confirmed, already expired and swept, or bogus)
- Lock exists but has expired (customer took too long)
- Payment fails

```
confirmBooking(lockId, amount)
    lock = activeLocks[lockId]
    if lock == null
        throw Error("Booking session not found or already expired")

    if lock.isExpired()
        releaseLock(lockId)
        throw Error("Seat hold expired, please reselect your seats")

    paymentSuccess = paymentService.charge(amount)
    if !paymentSuccess
        releaseLock(lockId)
        throw Error("Payment failed, seats released")

    show = lock.getShow()
    show.confirmSeats(lock.getSeatIds())
    booking = Booking(generateBookingId(), show, lock.getSeatIds(), amount)
    bookings[booking.getBookingId()] = booking
    activeLocks.remove(lockId)

    return booking
```

Note that both the expired-lock path and the failed-payment path call the same `releaseLock`, which does the actual state cleanup:

```
releaseLock(lockId)
    lock = activeLocks[lockId]
    if lock == null
        return
    lock.getShow().releaseHeldSeats(lock.getSeatIds())
    activeLocks.remove(lockId)
```

And a background sweep handles holds nobody ever comes back to confirm — this plays the same role `openExpiredCompartments` plays in the locker design, except here cleanup is fully automatic rather than requiring a staff action, because there's no physical package sitting in a held seat:

```
expireStaleLocks()
    for lockId, lock in activeLocks
        if lock.isExpired()
            releaseLock(lockId)
```

In a real deployment this runs on a timer (e.g. every 30 seconds), not on-demand.

## Verification

Trace two users racing for the same seat, the way the locker doc traces a deposit/pickup pair.

**Show S has seats {A1, A2}, both free. `activeLocks = {}`.**

User 1 holds A1:
```
holdSeats(S, ["A1"])
  isSeatAvailable("A1") -> true
  S.holdSeats(["A1"]) -> S.heldSeatIds = {A1}
  lock = SeatLock("L1", S, ["A1"], now+5min)
  activeLocks = {"L1": lock}
  returns "L1"
```

User 2 tries to hold the same seat a moment later:
```
holdSeats(S, ["A1"])
  isSeatAvailable("A1") -> S.heldSeatIds contains A1 -> false
  throws Error("Seat A1 is no longer available")
```
Correct — User 2 is rejected before anything is mutated, and `activeLocks` is unchanged.

User 1 pays successfully:
```
confirmBooking("L1", 250)
  lock exists, not expired
  paymentService.charge(250) -> true
  S.confirmSeats(["A1"]) -> heldSeatIds = {}, bookedSeatIds = {A1}
  booking = Booking("BMS-001", S, ["A1"], 250)
  activeLocks = {}
  returns booking
```

Now A1 is permanently booked, correctly reflected as unavailable to any future `holdSeats` call via `isSeatAvailable`.

**Expiry case:** User 3 holds A2, then abandons the tab.
```
holdSeats(S, ["A2"]) -> lock "L2", expiresAt = now+5min, S.heldSeatIds = {A2}
...6 minutes pass...
expireStaleLocks()
  L2.isExpired() -> true
  releaseLock("L2") -> S.heldSeatIds = {}, activeLocks = {}
```
A2 is free again for the next user, without anyone having to explicitly cancel.

## Complete Code Implementation

Matching your existing `org.example` package layout — these slot in alongside your current `Show`, `Theatre`, `Screen`, and `Seat` classes (which today track occupancy with a plain `List<Integer> bookedSeatIds` and no hold/lock concept — the classes below are the version that closes that gap).

**Show.java** (per-show seat state)
```java
package org.example.models.theatre;

import org.example.models.movies.Movie;

import java.util.HashSet;
import java.util.Set;

public class Show {
    private final String showId;
    private final Movie movie;
    private final Screen screen;
    private final long startTime;
    private final Set<String> bookedSeatIds = new HashSet<>();
    private final Set<String> heldSeatIds = new HashSet<>();

    public Show(String showId, Movie movie, Screen screen, long startTime) {
        this.showId = showId;
        this.movie = movie;
        this.screen = screen;
        this.startTime = startTime;
    }

    public synchronized boolean isSeatAvailable(String seatId) {
        return !bookedSeatIds.contains(seatId) && !heldSeatIds.contains(seatId);
    }

    public synchronized void holdSeats(Set<String> seatIds) {
        heldSeatIds.addAll(seatIds);
    }

    public synchronized void releaseHeldSeats(Set<String> seatIds) {
        heldSeatIds.removeAll(seatIds);
    }

    public synchronized void confirmSeats(Set<String> seatIds) {
        heldSeatIds.removeAll(seatIds);
        bookedSeatIds.addAll(seatIds);
    }

    public Movie getMovie() { return movie; }
    public Screen getScreen() { return screen; }
    public String getShowId() { return showId; }
}
```

**SeatLock.java**
```java
package org.example.models.booking;

import org.example.models.theatre.Show;

import java.time.Instant;
import java.util.Set;

public class SeatLock {
    private final String lockId;
    private final Show show;
    private final Set<String> seatIds;
    private final Instant expiresAt;

    public SeatLock(String lockId, Show show, Set<String> seatIds, Instant expiresAt) {
        this.lockId = lockId;
        this.show = show;
        this.seatIds = seatIds;
        this.expiresAt = expiresAt;
    }

    public boolean isExpired() {
        return Instant.now().isAfter(expiresAt);
    }

    public Show getShow() { return show; }
    public Set<String> getSeatIds() { return seatIds; }
    public String getLockId() { return lockId; }
}
```

**Booking.java**
```java
package org.example.models.booking;

import org.example.enums.BookingStatus;
import org.example.models.theatre.Show;

import java.util.Set;

public class Booking {
    private final String bookingId;
    private final Show show;
    private final Set<String> seatIds;
    private final double amount;
    private final BookingStatus status;

    public Booking(String bookingId, Show show, Set<String> seatIds, double amount) {
        this.bookingId = bookingId;
        this.show = show;
        this.seatIds = seatIds;
        this.amount = amount;
        this.status = BookingStatus.CONFIRMED;
    }

    public String getBookingId() { return bookingId; }
    public BookingStatus getStatus() { return status; }
}
```

**MovieBookingSystem.java** (orchestrator — the interesting methods)
```java
package org.example.services;

import org.example.models.booking.Booking;
import org.example.models.booking.SeatLock;
import org.example.models.theatre.Show;

import java.time.Instant;
import java.util.Map;
import java.util.Set;
import java.util.UUID;
import java.util.concurrent.ConcurrentHashMap;

public class MovieBookingSystem {
    private final Map<String, SeatLock> activeLocks = new ConcurrentHashMap<>();
    private final Map<String, Booking> bookings = new ConcurrentHashMap<>();
    private final PaymentService paymentService = new PaymentService();

    public synchronized String holdSeats(Show show, Set<String> seatIds) {
        if (seatIds.isEmpty()) {
            throw new IllegalArgumentException("No seats selected");
        }
        for (String seatId : seatIds) {
            if (!show.isSeatAvailable(seatId)) {
                throw new IllegalStateException("Seat " + seatId + " is no longer available");
            }
        }

        show.holdSeats(seatIds);
        String lockId = UUID.randomUUID().toString();
        SeatLock lock = new SeatLock(lockId, show, seatIds, Instant.now().plusSeconds(300));
        activeLocks.put(lockId, lock);
        return lockId;
    }

    public Booking confirmBooking(String lockId, double amount) {
        SeatLock lock = activeLocks.get(lockId);
        if (lock == null) {
            throw new IllegalStateException("Booking session not found or already expired");
        }
        if (lock.isExpired()) {
            releaseLock(lockId);
            throw new IllegalStateException("Seat hold expired, please reselect your seats");
        }

        boolean paid = paymentService.processPayment(amount);
        if (!paid) {
            releaseLock(lockId);
            throw new IllegalStateException("Payment failed, seats released");
        }

        Show show = lock.getShow();
        show.confirmSeats(lock.getSeatIds());
        Booking booking = new Booking(UUID.randomUUID().toString(), show, lock.getSeatIds(), amount);
        bookings.put(booking.getBookingId(), booking);
        activeLocks.remove(lockId);
        return booking;
    }

    public void releaseLock(String lockId) {
        SeatLock lock = activeLocks.remove(lockId);
        if (lock != null) {
            lock.getShow().releaseHeldSeats(lock.getSeatIds());
        }
    }

    public void expireStaleLocks() {
        activeLocks.forEach((id, lock) -> {
            if (lock.isExpired()) {
                releaseLock(id);
            }
        });
    }
}
```

Notice the `synchronized` on `holdSeats` and on `Show`'s mutators — this is the single-process stand-in for the concurrency-safety discussion the requirements called out. It's enough to make the check-then-act sequence atomic within one JVM; it is **not** enough once you run more than one instance of this service, which is exactly what the first extensibility question below addresses.

## Extensibility

Same purpose as in the locker doc — these are follow-ups an interviewer uses to probe how your design evolves, not things you're expected to fully implement live.

### 1. "Your `synchronized` block only works on one server. How do you prevent double-booking across multiple instances?"

"Right — `synchronized` guards a single JVM's memory, but BookMyShow runs many instances behind a load balancer, so two requests for the same seat could land on different machines and both pass the in-memory check. I'd move the source of truth for seat state into the database and rely on it for atomicity instead of application-level locks.

Concretely: give `booked_seats` a composite unique constraint on `(show_id, seat_id)`, and have `holdSeats` attempt an `INSERT ... ON CONFLICT DO NOTHING` (or the equivalent) for every seat in the batch inside one transaction. If any row conflicts, roll back the whole transaction — that's the DB enforcing the same all-or-nothing semantics we had in-process, but correctly across every instance. A distributed lock (Redis `SETNX` with a TTL matching the 5-minute hold) is the alternative if you want the lock/expiry semantics to live outside the DB entirely, but a unique constraint is usually simpler and just as correct."

### 2. "How would you support cancellations and refunds?"

"`BookingStatus` already has room for this — add `CANCELLED` and give `Booking` a `cancel()` method. The flow would be: `MovieBookingSystem.cancelBooking(bookingId)` looks up the booking, calls `show.releaseHeldSeats` (renamed conceptually to `releaseBookedSeats`, or a new `Show.cancelSeats(seatIds)` that moves seats out of `bookedSeatIds` entirely) so the seats become bookable again, flips the booking's status to `CANCELLED`, and kicks off a refund through `PaymentService`. The main new decision is a cancellation policy — e.g. no refund inside 2 hours of showtime — which would live as a check in `cancelBooking` before touching any state."

```
cancelBooking(bookingId)
    booking = bookings[bookingId]
    if booking == null or booking.status == CANCELLED
        throw Error("Invalid booking")
    if !isCancellable(booking)          // policy check, e.g. time-to-showtime
        throw Error("Booking is no longer cancellable")

    booking.getShow().releaseBookedSeats(booking.getSeatIds())
    booking.setStatus(CANCELLED)
    paymentService.refund(booking.getAmount())
```

### 3. "How would you add dynamic/surge pricing?"

"Right now `Show.getPriceForSeat` looks up a flat per-category price. I'd replace the flat lookup with a small `PricingStrategy` interface — `calculatePrice(show, seatCategory)` — and inject an implementation into `Show` (or into the orchestrator, so it's swappable without touching `Show` at all). A `DemandBasedPricingStrategy` could factor in how many seats are already booked for that show relative to capacity; a `TimeBasedPricingStrategy` could factor in how close it is to showtime. This is the Strategy pattern — same idea as swapping `getAvailableCompartment`'s exact-match logic for a fallback-by-size version in the locker doc, just applied to pricing instead of allocation."

### 4. "What about group bookings or a waitlist when a show sells out?"

"Group bookings mostly fall out of what we already have — `holdSeats` already takes a set of seat IDs, so booking 6 seats together is the same code path as booking 1. The interesting piece is a waitlist for sold-out shows: I'd add a `Waitlist` entity per show (a queue of `(userId, seatCount, requestedAt)`), and when `Show.releaseHeldSeats` or `cancelBooking` frees up seats, check the front of that show's waitlist and offer them a short-lived hold — reusing `SeatLock` for that offer window — before the seats go back into general availability. That keeps the hold/expiry machinery we already built as the mechanism, rather than inventing a second one."
