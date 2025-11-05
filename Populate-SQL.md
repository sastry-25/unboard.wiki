```
create table ITEM (
	ID int auto_increment primary key,
    ITEM_NUMBER int,
    NAME varchar(255),
    DESCRIPTION varchar(255),
    UNIT_PRICE double,
    PLAYERS varchar(255),
    TIME varchar(255),
    AGE varchar(255),
    AVAILABLE_QUANTITY int
);

create table CUSTOMER_ORDER (
	ID int auto_increment primary key,
    CUSTOMER_NAME varchar(255),
    CUSTOMER_EMAIL varchar(255),
    SHIPPING_INFO_ID_FK int,
    PAYMENT_INFO_ID_FK int,
    STATUS varchar(255) default 'New'
);

create table CUSTOMER_ORDER_LINE_ITEM (
	ID int auto_increment primary key,
	ITEM_NUMBER int,
    ITEM_NAME varchar(255),
    QUANTITY int,
    CUSTOMER_ORDER_ID_FK int
);

create table PAYMENT_INFO (
	ID int auto_increment primary key,
    HOLDER_NAME varchar(255),
    CARD_NUM varchar(255),
    EXP_DATE varchar(255),
    CVV varchar(3)
);

create table SHIPPING_INFO (
	ID int auto_increment primary key,
    ADDRESS1 varchar(255),
    ADDRESS2 varchar(255),
    CITY varchar(255),
    STATE varchar(255),
    COUNTRY varchar(255),
    POSTAL_CODE varchar(255),
    EMAIL varchar(255)
);

INSERT INTO ITEM (ITEM_NUMBER, NAME, DESCRIPTION, UNIT_PRICE, PLAYERS, TIME, AGE, AVAILABLE_QUANTITY) VALUES (
	1,
    "Strategy Master",
    "Perfect for strategic thinkers! Build your empire and outwit your opponents.",
    9.99,
    "2-4 players",
    "60-90 min",
    "12+",
    15
);
INSERT INTO ITEM (ITEM_NUMBER, NAME, DESCRIPTION, UNIT_PRICE, PLAYERS, TIME, AGE, AVAILABLE_QUANTITY) VALUES (
	2,
    "Family Fun Night",
    "Easy to learn, fun for all ages. The perfect game for family gatherings.",
    14.99,
    "3-6 players",
    "30-45 min",
    "8+",
    20
);
INSERT INTO ITEM (ITEM_NUMBER, NAME, DESCRIPTION, UNIT_PRICE, PLAYERS, TIME, AGE, AVAILABLE_QUANTITY) VALUES (
	3,
    "Quick Draw Deluxe",
    "Fast-paced drawing and guessing game. Creativity meets competition!",
    19.99,
    "4-8 players",
    "20-30 min",
    "10+",
    12
);

INSERT INTO ITEM (ITEM_NUMBER, NAME, DESCRIPTION, UNIT_PRICE, PLAYERS, TIME, AGE, AVAILABLE_QUANTITY) VALUES (
	4,
	"Mystery Manor",
    "Solve the mystery before time runs out. Clues, suspects, and surprises!",
    24.99,
    "2-6 players",
    "45-60 min",
    "14+",
    25
);

INSERT INTO ITEM (ITEM_NUMBER, NAME, DESCRIPTION, UNIT_PRICE, PLAYERS, TIME, AGE, AVAILABLE_QUANTITY) VALUES (
	5,
    "Adventure Quest",
    "Epic cooperative adventure. Work together to save the kingdom!",
    29.99,
    "1-5 players",
    "90-120 min",
    "12+",
    18
);
```