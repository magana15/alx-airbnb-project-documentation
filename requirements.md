PROPERTY MANAGEMENT

Feature Overview

Hosts can create, view, update, and delete property listings. Each property includes details such as name, description, location, and price per night.

Functional Requirements

Add Property-A host can create a new property by entering required details.
Edit Property-Hosts can update property information (name, description, price, etc.).
Delete Property-Hosts can delete their properties if no active bookings exist.
View Properties-Users can view all available properties, filter by location, and sort by price.
View Property Details-Users can see property details including description, host info, and reviews.
Host-Property Link-Each property is linked to a host (host_id foreign key).
Timestamps-created_at and updated_at track record history.
Non-Functional Requirements

Data Integrity-Property must always reference a valid host.
Security-Only property owners (hosts) can modify or delete their own listings.
Usability-The API should support searching and filtering.
Scalability-Should support thousands of listings without performance degradation.
Database Tables Involved

Property - info on the properties.

User -Provides host information via host_id.
