<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>ER Diagram and Relationships</span></h1><h2><span>Overview</span></h2><p><span>The Entity-Relationship (ER) model describes the structure of the Event Ticketing and Seating Management System database. It identifies the main entities, their attributes, and the relationships between them.</span></p><p><span>The database contains 11 tables representing users, events, venues, seats, tickets, payments, refunds, and scanning activities.</span></p><h2><span>Main Entities</span></h2>
Entity | Description
-- | --
USERS | Stores user information and roles
EVENT_CATEGORY | Classifies events
ORGANIZER | Stores event organizer information
VENUE | Stores venue information
SEAT_CATEGORY | Defines seat categories
SEAT | Represents individual seats in a venue
EVENT | Stores event details
TICKET | Records ticket bookings
PAYMENT | Stores payment transactions
REFUND | Records refund information
SCAN_LOG | Records ticket scanning activity

<h2><span>Primary and Foreign Keys</span></h2><p><span>Primary keys uniquely identify records in their respective tables. Foreign keys connect related tables and help maintain referential integrity.</span></p><p><span>For example, the </span><code><span>TICKET</span></code><span> table references a user, event, and seat. This links each ticket booking to the customer, event, and seat involved.</span></p><h2><span>Why the ER Model Is Important</span></h2><ul><li><p><span>Helps visualize the database structure.</span></p></li><li><p><span>Identifies relationships between entities.</span></p></li><li><p><span>Supports correct table design.</span></p></li><li><p><span>Reduces unnecessary duplication of data.</span></p></li><li><p><span>Helps establish primary keys and foreign keys.</span></p></li><li><p><span>Makes database maintenance and query development easier.</span></p></li></ul><h2><span>Note</span></h2><p><span>Use the actual SQL definitions in the repository as the final authority for exact cardinalities and optional relationships. The ER model should match the implemented primary keys, foreign keys, and uniqueness constraints.</span></p></body></html><!--EndFragment-->
</body>
</html>