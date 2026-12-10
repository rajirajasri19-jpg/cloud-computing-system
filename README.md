# Cloud Computing and Virtualization Project


print("-------------------------------------")
print(" CLOUD COMPUTING AND VIRTUALIZATION")
print("-------------------------------------")

# Cloud Storage
files = []

def upload_file():
    name = input("Enter file name: ")
    files.append(name)
    print("File uploaded successfully!")

def view_files():
    print("\nCloud Storage Files:")
    if files:
        for file in files:
            print("-", file)
    else:
        print("No files available")

# Virtual Machine
vm_status = "Stopped"

def start_vm():
    global vm_status
    vm_status = "Running"
    print("Virtual Machine Started Successfully!")

def stop_vm():
    global vm_status
    vm_status = "Stopped"
    print("Virtual Machine Stopped Successfully!")

while True:
    print("\n1. Upload File")
    print("2. View Files")
    print("3. Start Virtual Machine")
    print("4. Stop Virtual Machine")
    print("5. Check VM Status")
    print("6. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        upload_file()
    elif choice == "2":
        view_files()
    elif choice == "3":
        start_vm()
    elif choice == "4":
        stop_vm()
    elif choice == "5":
        print("VM Status:", vm_status)
    elif choice == "6":
        print("Thank you!")
        break
    else:
        print("Invalid Choice!")






