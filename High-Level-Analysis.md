# High-Level Context Diagram
<img width="792" height="731" alt="ContextDiagram drawio" src="https://github.com/user-attachments/assets/2cd9b9b9-a0af-4993-a66c-417adeeca7e9" />



# User Personas

## Event Attendee

Event attendees are individuals who use our platform to discover, explore, and purchase tickets for experiences such as concerts, festivals, comedy shows, conferences, community gatherings, workshops, and more. Attendees may browse as guests or create an account for a more personalized and seamless experience.
Through the platform, attendees can:
- Search and filter events by date, time, type, price range, organizer, or popularity
- View event details, images, and schedules
- Purchase tickets securely
- Access tickets and event updates
- Rate events and share feedback with other users
SimpleTix enables attendees to easily find events that match their interests, enjoy a smooth ticketing process, and engage with communities of shared experiences.

## Event Organizer
Event organizers are individuals or organizations who use our platform to create, manage, and promote their events. Organizers compose a diverse group of users from professional event promoters, local community leaders, educators, artists, and independent performers.

Though the platform, organizers can:

- Create event posts with detailed information, images, and schedules
- Establish ticket types, pricing tiers, ticket availability
- Monitor ticket sales
- Track attendance
- Apply promotions such as discounts, and featured listings 
- Communicate updates directly to registered attendees
- Collect feedback from users to improve future events

SimpleTix will allow organizers to reach wider audiences, efficiently oversee event planning logistics, and forge relationships with their client base.

## Administrator
Administrators are super users who oversee and maintain the integrity of the platform. They hold advanced permissions that allow them to create, review, update, and delete both events and user accounts. Administrators play a critical role in ensuring that events meet community standards and platform policies.
Through the platform, administrators can:
- Create, update, or remove events and accounts
- Flag events for policy or guideline violations
- Require event organizers to address and resolve flagged issues
- Edit or adjust ticket statuses as necessary (ex:, refunds, cancellations, transfers)
- Monitor platform activity to prevent misuse or fraudulent behavior
Provide oversight and support to ensure smooth operation for both organizers and attendees
SimpleTix empowers administrators to safeguard the platform’s quality, uphold compliance, and maintain trust across the event ecosystem.

# Epics
##  Manage Accounts

### Attendee
>Event Attendees can browse events as guests or create an account for a more personalized experience. With an account, they can manage their profile, securely access purchased tickets, receive event updates, and share feedback. They can also update account details or delete their account at any time.

- As an attendee, I want to purchase using just my email without creating an account, so that I can check out quickly with minimal friction.

### Organizer
>Event Organizers can register, log in, and manage their accounts. They can also edit their profile information, secure their accounts, and delete accounts when necessary.

- As an event organizer, I want to create an account by providing an email and password so that I can manage events on the platform.

- As an event organizer, I want to log into my account using my credentials so that I can access my organizer dashboard.

- As an event organizer, I want to reset my account via email if I forget my password so that I can regain access.

- As an event organizer, I want to add an extra layer of security by adding security questions to the login process so that my account is more secure.

- As an event organizer, I want to create, edit, and update my account profile so that my information is always accurate.

- As an event organizer, I want to delete my account so that I can permanently remove my information from the system.

### Administrator
>Administrators can perform CRUD operations on user accounts, enabling them to create, update, maintain, or remove accounts as necessary to keep the platform accurate and secure.

- As an admin, I want to be able to perform CRUD operations on accounts, so that accounts can be maintained or removed as necessary.

## Manage Events

### Attendee
>Attendees can be search, filter, and view events based on criteria like date, time, type, price, or popularity. Each event includes details such as descriptions, images, schedules, and ticket options.

- As an attendee, I want to see date/time, venue, description, ticket types, and pricing/fees, so that I can decide whether the event suits me.

- As an attendee, I want to choose the performance date/time I’ll attend, so that my order is booked for the correct session.

- As an attendee, I want to pick a ticket type (GA/Premium/VIP) and quantity, so that I purchase the experience I want within available capacity.

- As an attendee, I want to search by title/artist/venue, so that I can quickly find relevant events.

- As an attendee, I want to filter events by dates and location, so that I only see options that fit my schedule and area.

- As an attendee, I want to filter for events that offer my preferred ticket type, so that I can focus on the experience level I want.

- As an attendee, I want to see remaining tickets or “Sold out” and be blocked from buying when unavailable, so that I don’t waste time on impossible purchases.

### Organizer
>Event Organizers can manage all aspects of their events, including details, attendees, tickets, media, and communications with participants. They can also handle flagged events and waitlists to ensure smooth operations.
- As an event organizer, I want to perform CRUD operations for events details so that events can be managed.
  
  - As an event organizer, I want to edit event details so that attendees always see the most current and correct information.
  
  - As an event organizer, I want to edit event details so that attendees always see the most current and correct information.

  - As an event organizer, I want to manage tickets and capacity so that I can prevent overbooking and manage seating or venue limits.

  - As an event organizer, I want to cancel a scheduled event so that attendees know it will not take place and can plan accordingly.

- As an event organizer, I want to view the attendee list so that I can track interest and prepare accordingly.

- As an event organizer, I want to send an update to attendees so that everyone gets important changes or reminders quickly.

- As an event organizer, I want to respond to flagged events so that I can ensure compliance with platform guidelines and reinstate my event.

- As an event organizer, I want to manage event media so that my event page stays visually appealing and up to date.

- As an event organizer, I want to manage a waitlist so that attendees can join when tickets sell out and I can maximize attendance.

- As an event organizer, I want to set event reminders so that attendees are notified before the event and no-shows are reduced.

### Administrator
>Administrators can manage the integrity of the platform by performing CRUD operations on events, flagging events that violate guidelines, and overseeing remediation. They can also return flagged events to the event list once resolved or remove them if necessary.

- As an admin, I want to be able to flag an event if it is in violation of our guidelines so that flagged events will be removed from the event list until remediated

- As an admin, I want to be able to return a flagged event to a normal state or request additional remediation from an event organizer so that a flagged event will eventually e returned to the event list after remediation or removed if necessary.

- As an admin, I want to be able to perform CRUD operations on events, so that events can be maintained or removed as necessary.

## Manage Tickets

### Attendee
>Attendees can browse and purchase tickets for events through a secure checkout process. With or without an account, they can view ticket options, complete transactions, and receive digital tickets.

- As an attendee, I want to see an order confirmation with next steps, so that I know the purchase worked and what to expect.

- As an attendee, I want to receive my tickets by email as a PDF with unique QR codes, so that I can access and present them easily.

### Administrator
>Administrators can update the status of tickets, allowing them to be redeemed, revoked, or reinstated as necessary to ensure accurate event access and attendee management.

- As an admin, I want to be able to update the status of a ticket, so that a ticket can be appropriately remeemed, revoked, or reinstated as necessary.

##  Manage Insights

### Organizer
>Event Organizers can gather feedback after events and track key metrics like ticket sales, revenue, and attendance in order to improve performance and make business decisions.

- As an event organizer, I want to collect feedback so that I can gather attendee ratings and comments to improve future events.

- As an event organizer, I want to generate sales reports so that I can view revenue, tickets sold, and attendance metrics to make informed decisions.

## Manage Checkout & Payment

### Attendee
>Attendees can purchase tickets through a secure and streamlined checkout process. They can select ticket types, enter payment details, and complete transactions using supported payment methods.

- As an attendee, I want to start checkout with my email, selected date/type, and quantity, so that my order is created and I can proceed to payment.

- As an attendee, I want to review the full total (tickets + fees/taxes) and pay securely, so that I know the cost and can complete payment with confidence.

### Organizer
>Event Organizers can manage attendee payments, including handling refunds for cancellations or disputes, ensuring trust and transparency with customers.

- As an event organizer, I want to issue refunds so that attendees are reimbursed for canceled or disputed tickets and trust the platform.

