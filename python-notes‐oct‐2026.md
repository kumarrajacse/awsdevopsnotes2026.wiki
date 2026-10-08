import requests

response = requests.get(
    "https://jsonplaceholder.typicode.com/users",
    timeout=30
)

print("Status Code:", response.status_code)

users = response.json()

for user in users:
    print(user["id"], "-", user["name"], "-", user["email"])
===========================================================


name = "Sam"
age = 20

print("Hello,", name)
print("Next year you will be", age + 1)

===========================

age = 20

if age >= 18:
    print("You are an adult.")
else:
    print("You are under 18.")

=================================


status_code = 200

if status_code == 200:
    print("Service is healthy")
else:
    print("Service may have a problem")


===================================
= stores a value in a variable. == checks whether two values are equal. Change 200 to 500 and run it again.

status_code = int(input("Enter a status code: "))

if status_code == 200:
    print("Service is healthy")
else:
    print("Service may have a problem")

=================================================
status_code = int(input("Enter a status code: "))

if status_code == 200:
    print("Service is healthy")
elif status_code >= 500:
    print("Server error")
elif status_code >= 400:
    print("Request error")
else:
    print("Other status")

=============================================

status_codes = [200, 404, 503]

for code in status_codes:
    print("Checking:", code)

    if code == 200:
        print("Service is healthy")
    elif code >= 500:
        print("Server error")
    elif code >= 400:
        print("Request error")
    else:
        print("Other status")
=======================================
def describe_status(code):
    if code == 200:
        print("Service is healthy")
    elif code >= 500:
        print("Server error")
    elif code >= 400:
        print("Request error")
    else:
        print("Other status")


status_codes = [500, 404, 503]

for code in status_codes:
    print("Checking:", code)
    describe_status(code)

============================






