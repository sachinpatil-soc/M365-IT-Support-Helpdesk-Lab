# Ticket #001: New Employee Onboarding, Licensing & Security Group Assignment

## Ticket Details
* **Ticket ID:** INC-001
* **Category:** Identity & Access Management (IAM) / Onboarding
* **Priority:** Standard
* **Requester:** HR Department (Patil Tech Lab)
* **Environment:** Microsoft 365 Business Premium (`PatilTechLab.onmicrosoft.com`)

---

## User Request / Symptom
HR requested Microsoft 365 accounts, Business Premium licenses, and department-level access groups for five new employees joining across Sales, IT, Finance, and HR.

---

## Resolution Steps
1. Navigated to **Microsoft 365 Admin Center** (`admin.microsoft.com`) → **Users → Active users**.
2. Created five user accounts following the corporate `firstname.lastname` naming convention with auto-generated temporary passwords and forced password change at first sign-in.
3. Set usage location to **Germany** and assigned **Microsoft 365 Business Premium** licenses to each user.
4. Populated directory profile attributes (**Job Title** and **Department**) under each user's contact information for clean directory hygiene.
5. Created four department **Security Groups** (without Entra role-assignment enabled, following least-privilege principles) under **Teams & groups → Active teams & groups → Security groups** and assigned members:

| Employee | UPN (`@PatilTechLab.onmicrosoft.com`) | License | Security Group |
| :--- | :--- | :--- | :--- |
| Anna Weber | `anna.weber` | M365 Business Premium | `SG-Department-Sales` |
| Lukas Meyer | `lukas.meyer` | M365 Business Premium | `SG-Department-Sales` |
| Jignesh Patel | `jignesh.patel` | M365 Business Premium | `SG-Department-IT` |
| Julia Schneider | `julia.schneider` | M365 Business Premium | `SG-Department-Finance` |
| Pascal Fontey | `pascal.fontey` | M365 Business Premium | `SG-Department-HR` |

---

## Verification & Screenshots
* Verified all five accounts show **Active** status with **Microsoft 365 Business Premium** assigned.
* Verified each user appears under the correct department Security Group's **Members** tab.

![Active Users Licensed](../screenshots/01-active-users.png)
![Sales Security Group](../screenshots/01-sg-sales.png)

---

## End-User / HR Closure Note
> Hello HR Team,
>
> All five Microsoft 365 accounts have been provisioned with Microsoft 365 Business Premium licenses and added to their respective department Security Groups. Temporary login credentials have been securely provided for Day 1 onboarding; users will be prompted to set a new password upon first sign-in.
>
> Closing this ticket as resolved.
