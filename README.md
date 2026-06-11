# Kigali Smart Parking Management System 

## Compile and Run

```bash
g++ ./smart-parking.cpp -o sm-parking
./sm-parking.exe
```

## Default Parking Rates

| Vehicle Type | Rate (RWF/hour) |
|--------------|-----------------|
| Motorcycle   | 500             |
| Car          | 1,000           |
| Truck        | 2,000           |

Fees are calculated only at exit. Partial hours are billed as full hours (e.g. 15 min = 1 hour, 1h 20min = 2 hours).

## Menu Options

| Option | Description |
|--------|-------------|
| 1 | Add parking slot(s) with unique ID, vehicle type, and zone |
| 2 | Register vehicle entry and auto-allocate a matching available slot |
| 3 | Update hourly parking price (does not change completed history) |
| 4 | Process vehicle exit, calculate fee, release slot, store transaction |
| 5 | View all available slots |
| 6 | View currently parked vehicles |
| 7 | View completed parking history |
| 8 | View daily revenue (total from completed transactions) |
| 9 | Display all configured slots |
| 10 | Display current tariffs |
| 11 | Display all system data |
| 12 | Exit program |

## USE FLOW

1. **Add slots (Option 1)** — add 2 slots:
   - `M1`, Motorcycle, DOWNTOWN
   - `C1`, Car, KIMIRONKO

2. **Register entry (Option 2)** 
   - plate `RAB 123 A`, Car, entry time `08:00` after registration the ticket is being generated for your car
   - plate `RA 123 A`, MotorCycle, entry time `08:00` after registration the ticket is being generated for your motorcycle
   - plate `RAB 123 A`, Truck, entry time `08:00` after registration the ticket is being generated for your truck
   - plate `RDF 123 A`, Special Car, entry time `08:00` after registration the ticket is being generated for your government and special cars

3. **Exit (Option 4)** — plate `RAB 123 A`, exit time `09:15` → billed 2 hours × 1,000 = **2,000 RWF** then the reciept of having used our parking

4. **Update price (Option 3)** — change Car rate to 1,500 RWF/hour

5. **Register and exit another car** — verify new rate applies; old history still shows 1,000 RWF rate

6. **Try duplicate entry** — register same plate twice → rejected

7. **No slot available** — fill all Car slots, try another Car entry → graceful message

## Linear and Non-Linear Data structures used

- `vector<ParkingSlot>` — store and traverse all slots
- `unordered_map<string, int>` — O(1) slot lookup by Slot ID
- `unordered_map<string, ActiveParking>` — O(1) active vehicle lookup by plate
- `vector<ParkingTransaction>` — append-only completed transaction history

## OOP Features

- **Encapsulation Feature** — `TariffManager`, `ParkingSlot`, `ActiveParking`
- **Abstraction Feature** — `Printable` interface for display operations
- **Inheritance & Polymorphism Feature** — `ParkingSlot` and `ParkingTransaction` override `display()`

