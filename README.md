# Dictionary: room_no : (name, days, status)
hotel = {
    101: ("", 0, "Empty"),
    102: ("", 0, "Empty"),
    103: ("", 0, "Empty"),
    104: ("", 0, "Empty")
}

# View all rooms
def view_rooms():
    print("\nRoom Status:")
    for r in hotel:
        print("Room", r, ":", hotel[r])

# Check-in (allocate room)
def check_in():
    r = int(input("Enter room number: "))
    
    if hotel[r][2] == "Occupied":
        print("Room already occupied!")
    else:
        name = input("Enter customer name: ")
        days = int(input("Enter number of days: "))
        hotel[r] = (name, days, "Occupied")
        print("Room allocated successfully!")

# Check-out
def check_out():
    r = int(input("Enter room number: "))
    
    if hotel[r][2] == "Empty":
        print("Room already empty!")
    else:
        print("Customer", hotel[r][0], "checked out.")
        hotel[r] = ("", 0, "Empty")

# Main Program
while True:
    print("\n--- Hotel Menu ---")
    print("1. View Rooms")
    print("2. Check-in")
    print("3. Check-out")
    print("4. Exit")
    
    ch = input("Enter choice: ")
    
    if ch == '1':
        view_rooms()
    elif ch == '2':
        check_in()
    elif ch == '3':
        check_out()
    elif ch == '4':
        print("Program Ended")
        break
    else:
        print("Invalid choice")