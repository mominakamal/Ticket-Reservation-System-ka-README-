==============================
TICKET RESERVATION SYSTEM
==============================
Overview:
This Java-based desktop application is designed to simulate a dynamic and efficient ticket booking system.
It supports seat reservations and cancellations across multiple categories (VIP, Premium, Economy), 
using an optimized combination of data structures (AVL Tree, HashMap, Stack) for performance and scalability.


Features:
1. Book and cancel individual seats.
2. Auto-expiry feature to release unconfirmed bookings after 5 minutes.
3. GUI developed using Java Swing.
4. Save and load seat data from CSV files.
5. Handles group bookings and undo operations (stack support).


Technologies & Structures:
1. Java (GUI with Swing)
2. HashMap<String, Seat>: Constant-time seat access.
3. AVL Tree: Balanced binary search tree for category management.
4. Stack: Booking and cancellation history (for undo functionality).
5. CSV File I/O: Persistent storage.
6. HashMap for expiry tracking.


How to Compile & Run:
1. Ensure all Java files are in the same directory (MainGUI.java, etc.).
2. Compile:   javac *.java
3. Run:  java MainGUI
4. Make sure the input dataset "ticket_dataset.csv" is in the same folder.


Dataset Format:
CSV Header: seatNumber,category,price,customerName,isBooked
Example: V101,VIP,5000,Ali,true


Dataset Ranges:
1. VIP: V101 – V150
2. Premium: P101 – P200
3. Economy: E101 – E450


GUI Instructions:
1. Input seat number (e.g P112) and customer name, click "Book Seat".
2. Click "Cancel Seat" to cancel an existing booking.
3. "Seat Info" displays current seat status.
4. "Check Expiry" triggers removal of expired bookings.
5. "Save to File" writes the current system state into ticket_data_out.csv.


File Outputs:
1. ticket_data_out.csv: Saved output in original seat sorting (VIP → Premium → Economy).
2. Errors or invalid inputs are safely ignored or reported in the output window.


Conclusion:
This project combines data structures with modern GUI programming to create a fast, user-friendly,
and maintainable solution for real-time seat reservation management in public venues.
