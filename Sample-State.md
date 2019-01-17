# Sample State

```js
{
  entities: {
    listings: {
      1: {
        id: 1,
        user_id: 1,
        title: "Awesome 2 bedroom on the UES",
        thumb_img: '/assets/images/listings/:listing_id/thumbs/xyx.jpg',
        address: '11 East 78th st, Manhattan NY 11111',
        lat: 42.948273498,
        long: 91.3123234234,
        price: 23045,
        home_type: 'Apartment', //may need to make a separate table of home types if I get to the bonus of filtering by home type? Then have this point to an id rather than a string.
        description: 'lorem ipsum lorem ipsum lorem ipsum',
        max_guests: 4,
        amenities: ['Kitchen', 'Wifi', 'Hot Water'], // also may need to turn this into an array of ids that point to a set table of amenities with corresponding icons
        images: ['/assets/images/listings/listing_id/abc.jpg', '/assets/images/listings/listing_id/abc2.jpg']
        //rating? Trying to decide how I want to calculate it for search results and whether I should have a column for rating on the listing model itself, or if I should calculate it on the fly with the joins table... will need to think on it when I'm not super super tired
      },
      2: {
        id: 2,
        user_id: 2,
        title: "Tiny overpriced windowless room in the East village",
        thumb_img: '/assets/images/listings/:listing_id/thumbs/zzz.jpg',
        address: '12 East 1st, Manhattan NY 10000',
        lat: 42.448273498,
        long: 91.2123234234,
        price: 403045,
        home_type: 'Hole', 
        description: 'lorem ipsum lorem ipsum lorem ipsum',
        max_guests: 1,
        amenities: ['None'], 
        images: ['/assets/images/listings/listing_id/abc.jpg', '/assets/images/listings/listing_id/abc2.jpg']
        //rating? 
      },
    },
    users: {
      1: {
        id: 1,
        username: "joeshmoe",
        email: "joe@shmoe.com",
        booking_ids: [1],
        review_ids: [1],
        listing_ids: [2]
      },
      2: {
        id: 2,
        username: "janeshmoe",
        email: "jane@shmoe.com",
        booking_ids: [2],
        review_ids: [2],
        listing_ids: [1]
      },
    },
    reviews: {
      1: {
        id: 1,
        user_id: 1,
        listing_id: 2,
        review_body: 'This place should be condemned',
      }
      2: {
        id: 2,
        user_id: 2,
        listing_id: 1,
        review_body: 'Loved it',
      }
    },
    listing_availabilities: {
      1: {
        id: 1,
        listing_id: 1,
        start_date: 'SOME UTC TIMESTAMP',
        end_date: 'SOME UTC TIMESTAMP',
        // is_available: false --add a boolean in here? Still need to work out most the effective way to manage availability/blocked dates but again, once had more sleep... 
      },
      2: {
        id: 2,
        listing_id: 1,
        start_date: 'SOME UTC TIMESTAMP',
        end_date: 'SOME UTC TIMESTAMP',
        // is_available: true
      }
    },
    bookings: {
      1: {
        id: 1,
        user_id: 2,
        listing_id: 1,
        status: "Approved",
        guest_count: 3,
        start_date: 'SOME UTC TIMESTAMP',
        end_date: 'SOME UTC TIMESTAMP',
      },
      2: {
        id: 2,
        user_id: 1,
        listing_id: 2,
        status: "Pending",
        guest_count: 1,
        start_date: 'SOME UTC TIMESTAMP',
        end_date: 'SOME UTC TIMESTAMP',
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    duplicate_review: ["You cannot review the same listing twice"],
    // I'm sure I'll be adding more errors here as I go along
  },
  session: { currentUserId: 1, sessionToken: 'erdfsdfdf3glkjs23fdflks24' }
}
```