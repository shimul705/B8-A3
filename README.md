# EventHive

## Project Overview

EventHive is a PostgreSQL database for an event and ticket booking system. Organizers create events, and users book tickets for them.

The database stores users, events and bookings. From this data it can answer questions like which events were never booked, which tech events still have seats, and how much each popular event has earned.

## Design Considerations

- There are three tables: `users`, `events` and `bookings`. Each fact is stored in one place. For example, a booking keeps only the `event_id`, not the event title.
- `email` is unique, so two accounts cannot use the same email. Passwords are stored as hashes.
- `role` and `status` use `CHECK`, so only the allowed values can be saved.
- `title` is not unique because different events can share a title.
- `available_seats` starts equal to `total_seats` and always stays between 0 and `total_seats`.
- Money uses `NUMERIC` with two decimal places, because `FLOAT` can give rounding errors.
- Date and time columns use `TIMESTAMPTZ`, so an event time is correct in any time zone.
- `total_price` is saved when the booking is made. If the event price changes later, old bookings keep their original total.
- Cancelling a booking changes its `status` and gives the seats back. The row is not deleted, so the history stays.
- The same user can book the same event more than once, so there is no unique rule on `event_id` and `attendee_id` together.
- Some rules need data from more than one row or table, so a `CHECK` cannot handle them. Examples are reducing seats after a booking and stopping organizers from booking their own event. These are written as business rules in the ERD. In a running system they would be handled by a trigger or a backend transaction.

## Table Details

Every table also has `created_at` and `updated_at` (`TIMESTAMPTZ`, required, default `now()`). `updated_at` should be refreshed whenever the row changes.

### users

| Attribute | Data type | Rules |
|---|---|---|
| id | INT | Primary key, auto generated |
| name | VARCHAR(100) | Required |
| email | VARCHAR(255) | Required, unique |
| password | VARCHAR(255) | Required, hashed |
| role | VARCHAR(20) | Required, `attendee` or `organizer`, default `attendee` |

### events

| Attribute | Data type | Rules |
|---|---|---|
| id | INT | Primary key, auto generated |
| title | VARCHAR(200) | Required |
| description | TEXT | Required |
| category | VARCHAR(50) | Required |
| date | TIMESTAMPTZ | Required, start date and time |
| location | VARCHAR(200) | Required |
| total_seats | INT | Required, more than 0 |
| available_seats | INT | Required, from 0 to `total_seats` |
| price | NUMERIC(10,2) | Required, 0 or more |
| organizer_id | INT | Required, foreign key to `users(id)` |

### bookings

| Attribute | Data type | Rules |
|---|---|---|
| id | INT | Primary key, auto generated |
| event_id | INT | Required, foreign key to `events(id)` |
| attendee_id | INT | Required, foreign key to `users(id)` |
| tickets_booked | INT | Required, at least 1 |
| total_price | NUMERIC(12,2) | Required, 0 or more, tickets × price at booking time |
| status | VARCHAR(20) | Required, `confirmed` or `cancelled`, default `confirmed` |

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| User organizes events | 1:N | N:1 | A user can organize zero or more events. Each event has one organizer. |
| User makes bookings | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to one user. |
| Event receives bookings | 1:N | N:1 | An event can have zero or more bookings. Each booking is for one event. |

Attendance between users and events is many-to-many (M:N). One user can attend many events, and one event can have many attendees. The `bookings` table works as the junction table for this. The organizer relationship is separate and uses `events.organizer_id`.

## ERD

[View the ERD](https://viewer.diagrams.net/?lightbox=1&nav=1&title=eventhive-erd.drawio#R7Z1tc9q4Fsc%2FjSfJm4wfwJCXQMg2s212b5re7t43GcUW4I2xWFnkoZ%2F%2BjuQn2TLBtGAJrLSTCbIs2%2FqdI%2F2RpSPDmSzfZkEIDdtcoJgYzrVh22C1uvQDMMdgGV9GkBi2bThTw5mkiYZtBn6SFb7AiCyCF0jz2GYEljA5MKUHPrED5vT%2BOi9i%2BfYbBqvFF%2BTD0LBN%2Fy3JbrmmmRThv6cpdpYyx9nVrCLha%2FAjvZKVZluBOSxlownfA58sskv0uJyfYDBfpM9rWcP0yBPwnucYraP0gobtzNhPcngJssLS%2FPEC%2BOiVS2LPiBEi2dNOYBhy9ZWcd7PhaH7jGEakyQnrGOI4OekFhGsopMbkPUxT4wVY0T8JeKJJ45gATNJqdHqGM%2FZQREAQQWw41xb7HIZgFQcs%2B7VJUxZB6H8G72hNsoKyT%2BMZisjX9GpW9jkp3RoYznhBlmFazCwIwwkKEWY35vgADmceuyOMniF3xPWG8GlmOOP0ESEm8G1jVVm8kUG0hAS%2FG7aZnpDBT83rKv34WhiI66RpC8427F4vSQRxkjDPSy64GPZNiuYDTI%2BBL5D6GNI9Na3xAuHgB0WTVR8Pjn1%2BDZYhiOAnCPxK0hgxd6qp9NSs6yj7GK0eAJ5DkiasUBAR9vj9sdEfm4Y9MS%2F7Rv%2FasCdGf2wVn%2FvXLDsmExTFBIOAsYEgJq%2BQti6%2Fiji37I2Yy5SdXkPKw%2F1BfjQFzH%2F%2BvhH0CmASgPAeegREc%2BaYHooi%2BrEgIrK78t0PaxOEwTwynGsPRoQ69DheAS%2BI5p%2FhLKPKO6hddlD0AvEsZA3bIvB9GNX4d3NeqeE3RCb6Zc89MDBLAJa5avvAQgaogstVCVeGYyMv6%2BAeZgvAbu8e9kcsQhFsFdb%2B4FiDrXTs3oHpOAKduz8eDNu8%2B%2Fb5M%2B0xbPO36d30fvQwvTZsc%2FT5%2B%2Bjvr%2FQP%2Buv2enr3cPvwt4ZJey9zW9PoHNbVmJzXmqVdzeLabWsWirlGtUjwwf3JlR28MLNyRQUKoyNKlMI3T72V3MpHtiJhhERN8t%2FR%2FeTT6P7cMs0LTUoNecJQfSxQNCgVpAdcgiDU2qNl7dF4VGy%2FnDssPnI7V1R9JHxE%2BcH556k3ltsRyRYgCaTNCsTu9y80K0UkSAJr%2ByDJt7vb%2F3ybamyKCJIViONXhPU7nLY1iWUN2xYlGesO6xLe3BWVJjklUZ2UnfXUW89GrGRrlJyWlikNiUlXKjmyj8WKeR4ThKGfXNM2FyBeaI4KSReMQv0ap3XZkjW422RLz94n5w5LlszM9ypX9kxHlCqFc556Y7mVz89JlD0T%2BkCedOU1zlZQP6lM9kxq%2BxDK9fRm9O0zTTsDhMDIh%2FDMsF3DdixaTZNP08nvhm0mz2ve3lEtw%2BekZZwhPAdR8APiM43%2FlwTN%2FvB7GAIC%2FUdAtKxpW9YMWx%2BNKWh3WNyUTV7RERmOlCh0qk576s1oQ2Kyx2U4ZqL0ebj9Mv36MPry58P%2FNDSVhmY4arvIoAi9nl9okioNzqxXvtYycrSMbblta5mCdoe1TNnkFdUyHClRy1Sd9tQb04bEZGsZjpnWMk2hSdcyHDWtZX6FpEQtw%2BIAiCvR%2BeSjWIreh0O%2FV2cGQ%2FvJcd39LEW%2FGvzcrFtn2NsXKb0Y%2FdchF8at4Gr0HLPM5eh5fSqyHL1k%2B8rpzgKZxAXpAjKpC9KbAZMnOwtkkpakHwzXHvFIFJgFn%2BNYlH4MOKWrzEcSED2hqX350ubCdJ60lJGyA0qXXXwxN3VV1UpCSBQsnI%2BefIO5HZJ0hZJg%2BmhuUxuTm46ElnzBkuDaNu3aAxGdvQRXEBBNTx194sPYw8GKBCjSKqVtldLmEnaRd5e1SsXsVVUsPC1Rtwi%2Be%2FItalNs0jUMD67m9d70rwdNTDEdwyOTG3XnqMDJlzAeIHCO0lO1fmlRv7S63L1Cu8vqhbd4VaVLzqlmdnXJYU%2B%2BJW1ES7piyXltHnjpd2bcpREy%2BZIlZ6b1SjNkCoy3AKJfB7UvVHpu%2ByMtgHT6dVBm6cqOrVA%2BNYMquYOe%2Fle8bYTkD6NQRpKnRx8HKgXGTygrLUS2o5IvQkLkAf3GR4oQGbQ%2Frzaj3WUxwlu8qoIk5ySKkrLDnnwT2oiWdHGS89JTVZoyk69ScmhaqTRDpsAUWkRA%2BBhDULNoSwuWAwsW25Qwk7YA3un5tGW7V3ZWLUerZm5t1XlPf9ZfQ2zy59ly4Lq8JKgpMAWm2nLEti8SykIGlp7PNGx3TlgNZR27BqyM1AEvIAhpFWu5I0nuOGZ7kZDroXdZ8tTYv3IRkjdQE6VPrTOffGO7C0J5QZQ3QOyyDNoFnMSgyhvIbZdDrBukCgj%2BuwYh00VVcSREWx5PH75Pp3eJVjJHd9fVM7RlqBNvOb3bFQ48PcWmfeU0aH%2BgiKHusl7KbV3VwaGEUM2mV4WTnnzzuR2S9KGgBJOofu6%2BfZne307OLdoS2RcamDJDQQmx5oNA6TMVwz80d2dGgLYTlT%2F2k%2B%2FdoePdyYh3Z7a%2FFpsnXqNibjoe%2Bq7qEKpqnBJGUeqIft3NwHiNcUpXQyWgXR4SaoxMvh4qMdsui%2B6nN9P76d1kSmPmscDF54F%2FobEqt7Zb754lTxLZElZ3y90%2FS5X13WpvoCWykruDlhrrT1XfQkukphdWHcMmWiI3BXeeOCaW8lWN3kdLoqrpt78UXPJOWoqoGsW30hJZyd1LS4kmVfnNtERqWtUcw3ZaIjetan6JpURV84TQcxDNxenK5QPHsKnWbAZdz6uzBX9w9WSa%2B9lUq2%2F2y7sV9Bq%2FfHL3h0u%2FZ%2Fx1zryFK7izFoda5t5aeZ0q8oKx4gHKSVEem8T9tQRsUl8jNoUmT4vy2CS9NjwYsr0ikqg7eUbHsc%2FWcSBVQH4%2BMsGsVY0UVdPmhlsCcJmTp5TVNrw3qKtwcoRW%2FYbMj11XO40wKqB5cpDdVj6NcKmgf3JeO06WSkal2pktdUxMVRBAgBAY%2BRBqDSRFA7W5nVcdcy2Dapy34hPqKiEeZE0wgaprd1UPNeWpgCTiiXZbFTWFpoIw4qmpO5H8yMCqoI5I4D1DEj%2FSBKgFkgSB1Op%2BYRu4S5mBdUB1tJu%2Fij6griCqcKvbt1106A60uTswVEAEVSh2WwftgE4FKVRht0PIycpzVsIOWBq4ohKJxbbSEZRk6aOm25TtI1xWHfSOi6Oy9SsXebKW2KaQ2y1FWFKlnW2ITl7EyVp4H0RcsluKuHRkACVGnqwluGsY7o1xmPLYk4J2euPCN9FJ4GZ6I0xnLbWPKxSCMr%2FXmACy1vG7ZWio4VCChkp4d1s%2BFTavrnJKOYmiiXfYDrSlDVgpIJVSWh%2Ftr3ahkakljlJmu6zmO%2FNQNAvwEvpnNTG4s%2Bc2b2kc7vNS5gk7G0QeDEPon2ljUEwG6fBNMqVQ481M9jqGKDmEkzJySPEgTnW85IZxUqRpVT6QUx05yUEPjgudCq%2FW1A7ndFw8VXhzpkM6SVU6fRkTiySHdVJG6Sge2KmOl9zQToo0r8oHd6ojp5XODuhUUDpqh3g6Lp4SlU4WNLzBSy3oz2G2wANhskBzFIFwWqSOMVpHPsyEDFeTCZ%2Fv6fPYmRAaYcxqd3q%2FBJH%2FB0MJI79I%2FgExekBfQPRe0U5WL8nKf2THb4IwuyiMfP7TW0D%2BSpem0L%2F%2FpumXvb45tK7cgW05ltUb9JNiCX7%2FKy%2BE4Pckrz10e%2F2hk%2F%2Fk1kAr5uOQUbYZozX2sj6JridIkkmm1bbEvMQwBCR4KV%2BmjnsBPT97Nzt4DEXRYxnO6E6wBwLfSBmzoFionwQeCEfpgWXg%2B8xSqqG7hNBeGxTvHqJ0uVe98ptFd9hMs%2FT26G2PoShV7gxnZJ1KLV9VmjRJtWxv3LclPlhN9yo1bR%2B2pgeD%2FtY35VfmYWp6CZ6703OYl06f6zysD7qKvt3rDfr57%2F6%2Bu4qPv0vv1lmMMAbvXIZ0xKAo%2BU%2BaUNib7dIBA97iBql5FUaTlPmzfRGzqpPvh%2FKdVfMI1u21kGkNn3gf1HPKPf2gJkb4gWtY7H%2B4JvP4%2Bx7b7lfagv5A%2FPIyOFDvg6EHg5cudUDuxg7IOlAHVHwpUacHspzB1YG7oMy0Tr4XspxhtS57V%2B11REU9n3hfZFmuKa0zKmpZ7I%2FKjejxd0mW41QN2nXFPml4oD6JBCQUF9lNaSv6iTaItjm9v25Q11wN2m6NqVbGNTeS2IeMqr6UEyqzb9bNODP3oKIioSpHLDQFnRtI89EJhF%2BS9tg8T78smSDy84hmF9zUQ9pLJ9E8DNv0QMQWXtDSDNtc0o46OykvA7EzWGJ%2BygIwjOkJWaSM%2BJK7UNE5JndIFvSMf9aRRwIUsZ6UDmfb5gzRWwnIZbJ05N81ojC5IYosKSsJULuBK4ABgXk%2Fi6J4EawuBasqNA21GB%2FEi%2FzD6yIg8OsKsG7%2BFYPVRuuznN08v%2BLZffqvboTeZT%2BHCbzfbzpDbrgHG8XrsEaCjtdxEMGYMksz5NZhXeaGdlnes9NcrmO2EgimqFNbfQ3IghaEmNEka4vO8lPPaHljlGeJc1Oldpi8gHlaE2bU1Kaz85JsESJ5TmqoAU1Hr1F2j7xd2%2FRKI3peNlm3tGwJQ3%2FtscuDFxCE1MYfYwiYPz29C%2BvHaWG3JLNsDP%2BBHmElBrPkVjCrBvabIETdBb4y%2Bwek5G4OLWmSTBdO7gSU7mue9G%2BpG%2BZ3BLzn3NGfIVwVWTB65YrknzLO7yipNw%2Bto%2FSmo%2FwB6UVAwoH5N6YVuYb8LfcuhaVjrBZi8MJKq1kQRs%2F4DAjjlp3jLUA0ZxfyUX5PBK09agso5G%2Bcv3qflvWQ1AZYCo1iYQxFhqwNXKKExyKxJdYMT9h3BtoCFyEVJ1zb%2BMhCJyUPmNziOgr%2BLVeIS2%2BJf12WWcUMQ9ZusVvA7%2FnqOMaYftnia%2BEcMNckCwxh1szGFx%2B1jObPN4bbut7yu8ZEBwm6x5%2BZda3jkwMG7tNB%2Bu%2BrgSg8LauuB88l6680jyGcsx620j5%2BYuQIYoyBz1kC3b4ibeNWOFgC9ijP8D2xqZvi6AxhSKs8PVq0r6keSHIlXXhN153nT79npPnTfv0JhihxPZQVkp9gDCb0f3YGfAMeCd%2BFbMiw3TDtvJOcdEwgaxQSR1LWLhM9LtjlFfvZ11eiwXbL7Dl7MkzDvsGIaqliRACD1eIL8mGRww%2FAHIMll2kW0Dqb%2Fh8%3D)

![EventHive ERD](erd/eventhive-erd.png)

## Query Explanations

All four queries are in [queries.sql](queries.sql).

### Query 1: Booking history

Shows every booking with the attendee name and event title. `bookings` is joined with `users` and `events` using `INNER JOIN`. Every booking has a valid user and event because of the foreign keys, so no booking is lost. There is no filter on status, so cancelled bookings are included.

### Query 2: Events with no booking history

Finds events that were never booked. For each event, the subquery looks for a row in `bookings`, and `NOT EXISTS` keeps the event only if nothing is found. The status is not checked, because a cancelled booking is still part of the history.

### Query 3: Available tech events

Lists tech events that have at least one seat and start on or after 1 February 2027, 09:00 Dhaka time. All three conditions must be true, so they are joined with `AND`. The `+06` offset fixes the cutoff to Dhaka time, and `>=` includes an event that starts exactly at that time.

### Query 4: Ticket sales and revenue

Shows sales for events with more than two confirmed bookings. `WHERE` removes cancelled bookings before grouping. `GROUP BY` makes one group per event ID, so events with the same title stay separate. `HAVING` then keeps only the groups with more than two bookings. Revenue is the sum of the saved `total_price`, not the current event price.

## Viva Video

[Watch the viva](https://drive.google.com/drive/folders/1T99CYjfRd3NPck9DqWRaUFm12N8erq-4)

## Conclusion

This design shows how three related tables can run a full booking system without repeating data. Primary and foreign keys keep the rows connected correctly, and constraints stop wrong data from being saved. Saving the price at booking time and keeping cancelled bookings are small decisions, but the history and revenue reports depend on both.
