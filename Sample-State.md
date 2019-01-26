# Sample State

```js
{
  entities: {
    displayed_listing: {
      1: {
        ...listing info
      }
    }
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
        rating: 4.3,
        home_type: 2, 
        description: 'lorem ipsum lorem ipsum lorem ipsum',
        max_guests: 4,
        amenities: [2, 1, 4], 
        images: ['/assets/images/listings/listing_id/abc.jpg', '/assets/images/listings/listing_id/abc2.jpg'],
        listing_availabilities_ids: [2,4,5],
        booking_ids: [2]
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
        rating: 1,
        home_type: 6, 
        description: 'lorem ipsum lorem ipsum lorem ipsum',
        max_guests: 1,
        amenities: [2,4], 
        images: ['/assets/images/listings/listing_id/abc.jpg', '/assets/images/listings/listing_id/abc2.jpg'],
        listing_availabilities_ids: [1,9,10],
        booking_ids: [1]
      },
    },
    users: {
      1: {
        id: 1,
        username: "joeshmoe",
        email: "joe@shmoe.com",
        booking_ids: [1],
        listing_ids: [2]
      },
      2: {
        id: 2,
        username: "janeshmoe",
        email: "jane@shmoe.com",
        booking_ids: [2],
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

      },
      2: {
        id: 2,
        listing_id: 1,
        start_date: 'SOME UTC TIMESTAMP',
        end_date: 'SOME UTC TIMESTAMP',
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
    },
    home_types: {
      1: {
        id: 1,
        name: 'House'
      },
      2: {
        id: 2,
        name: 'Apartment'
      },
      3: {
        id: 3,
        name: 'Boat'
      },
    }
    amenities: {
      1: {
        id: 1,
        name: 'A/C'
      },
      2: {
        id: 2,
        name: 'Heat'
      },
      3: {
        id: 3,
        name: 'Kitchen'
      },
    }

  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    listing: ["You cannot review the same listing twice"],
    booking: ["This listing is not available for your selected dates"],
  },
  session: { currentUserId: 1, currentUserName: 'Joe' }
}
```