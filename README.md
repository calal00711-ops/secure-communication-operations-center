# Secure Communication Operation Center

# Start

username = input("What is your username: ")
password = input("Enter password: ")
clearance = ""

# Users

admin_user = {
    "username": "Admin",
    "password": "Admin123",
    "clearance": "Top Secret"
}

analyst_user = {
    "username": "Analyst",
    "password": "Analyst123",
    "clearance": "Secret"
}

engineer_user = {
    "username": "Engineer",
    "password": "Engineer123",
    "clearance": "Confidential"
}

# User Database

user_database = [
    admin_user,
    analyst_user,
    engineer_user
]

# Authentication

for user in user_database:

    if username == user["username"]:

        if password == user["password"]:

            print("Authentication Successful")

            clearance = user["clearance"]

            print("Clearance Level:", clearance)
            print("\nAsset Inventory")

            break

        else:

            print("Authentication Failed")
            break

# Create Asset Records

server = {
    "hostname": "Server1",
    "ip_addr": "192.168.1.10",
    "level": "Top Secret",
    "steward": "Admin"
}

router = {
    "hostname": "Router1",
    "ip_addr": "192.168.1.1",
    "level": "Secret",
    "steward": "Analyst"
}

workstation = {
    "hostname": "Workstation1",
    "ip_addr": "192.168.1.50",
    "level": "Confidential",
    "steward": "Engineer"
}

# Asset Inventory

asset_inv = [
    server,
    router,
    workstation
]

# Asset Review
granted = 0 
denied = 0 

for asset in asset_inv:

    if clearance == "Top Secret":
        print("Access Granted")
        granted += 1
    elif clearance == "Secret":
        if asset["level"] == "Secret":
            print("Access Granted")
            granted += 1
        elif asset["level"] == "Confidential":
            print("Access Granted")
            granted += 1 
        else:
            print("Access Denied")
            denied += 1
    elif clearance == "Confidential":
        if asset["level"] == "Confidential":
            print("Access Granted")
            granted += 1
        else:
            print("Access Denied")
            denied += 1
    
    
    print(f"Hostname: {asset['hostname']}")
    print(f"Level: {asset['level']}")
    print(f"Steward: {asset['steward']}")
    print('Granted',granted)
    print('Denied', denied)

    print("\nSecurity Report")

print("Username:", username)
print("Clearance:", clearance)

print("Authorized Assets:", granted)
print("Denied Assets:", denied)
