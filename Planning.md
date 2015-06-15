## Current Data Fields
- Membership Application Forms
  - Membership Application Type (One of): New / Reinstated / Renewal
  - Membership Application Term (Dates): Beginning / Ending
  - Name (Strings): First / Middle / Last
  - Gender (One of): Male / Female
  - Email (Email): User Email
  - Phone Numbers (List of Phone Numbers): Home / Mobile / Work
  - Address (Strings): Mail Stop / Addr 1 / Addr 2 / City / State / Country (One of) / Zip
- Agenda/Attendance

## Planned Data Fields
- Guest Membership Application:
  - Name (Strings): First / Middle / Last
  - Gender (One of): Male / Female
  - Email (Emails): Email / Confirmation
  - Password (Password): Password / Confirmation
- Membership Application:
  - [Implicit] Club ID
  - Membership Application Type (One of): New / Reinstated / Renewal
  - Membership Application Term (Dates): Beginning / Ending
  - [Exclude If On File] Address (Strings): Mail Stop / Addr 1 / Addr 2 / City / State / Country (One of) / Zip
  - [Exclude If On File] Phone Numbers (List of Phone Numbers): Home / Mobile / Work
  - (considering...) Payment Information

## Phases of Membership
- Membership Transition:
  - Visitor + User account sign-up = Guest
  - Guest + Membership Application = Prospective Member
  - Prospective Member + Approval + Payment = Member
  - Member + Election/Appointment = Officer
  - Member/Officer - Payment = Alumnus
  - Alumnus + Membership Application + Approval + Payment = Member
- Pre-Membership/Guest
- Membership
- Membership+/Officers
- Post-Membership/Alumnus/Lapsed Members

## Architecture
- Shared user database across clubs
- Each club can potentially have their own database, configs, etc.
- Default names, configs, etc. available, in case of recovery.
- Add-on modules to fit club's needs:
  - Vertical Modules (Areas of Business)
    - Attendance
    - Mentorship
  - Horizontal Modules (Cross-cutting functions)
    - Mailing List
    - Metrics/Statistics

## References
http://guides.rubyonrails.org/association_basics.html