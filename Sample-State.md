```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'BobbyBuilder',
        email: 'bobbybuilder@mymail.com',
        bio: 'I am a builder'
      },
      2: {
        id: 2,
        username: 'FixitFelix',
        email: 'fixitfelix@mymail.com',
        bio: 'I can fix it!'
      }
    },
    listings: {
      1: {
        id: 1,
        title: 'Dog-out here!',
        description: 'Dynamic parks in the area! Come relax on our cozy beds!',
        host_id: 1,
        street_address: '123 fake street',
        city: 'dogville',
        postal_code: '98765',
        country: 'USA',
        longitude: 37.798967,
        latitude: -122.403546,
        price: 20,
        num_of_beds: 1,
        cat_friendly: true,
        created_at: Tue, 23 Apr 2020 00:03:21 +0430,
        updated_at: Tue, 25 Apr 2020 00:10:05 +3001
      },
      5: {
        id: 5,
        title: 'Dogtown in our town!',
        description: 'Let your dog explore and paint the town red!',
        host_id: 2,
        street_address: '532 state street',
        city: 'spotville',
        postal_code: '94321',
        country: 'USA',
        longitude: 37.7988248,
        latitude: -122.4019536,
        price: 10,
        num_of_beds: 3,
        cat_friendly: false,
        created_at: Wed, 2 Apr 2020 10:20:02 +1050,
        updated_at: Fri, 15 Mar 2021 08:40:50 +4300
      }
    },
    reservations: {
      1: {
        id: 1,
        start_date: Wed, 02 Jan 2020,
        end_date: Fri, 05 Jan 2020,
        guest_id: 1,
        listing_id: 1,
        num_of_guests: 2,
        created_at: Wed, 1 Jan 2020 11:20:02 +1050,
        updated_at: Wed, 1 Jan 2020 12:30:52 +1300
      },
      8: {
        id: 8,
        start_date: Mon, 04 Jul 2020,
        end_date: Fri, 23 Aug 2021,
        guest_id: 1,
        listing_id: 1,
        num_of_guests: 2,
        created_at: Mon, 2 Jun 2020 11:22:02 +2050,
        updated_at: Tue, 3 Jun 2021 09:10:20 +1200
      }
    },
    reviews: {
      1: {
        id: 1,
        reviewer_id: 2,
        listing_id: 5,
        rating: 5,
        body: 'My dog was very happy upon retrieval! Updates were sent daily about my dog stay!',
        created_at: Wed, 2 Apr 2020 09:45:02 +4050,
        updated_at: Wed, 2 Apr 2020 10:22:31 +4221
      }
      16: {
        id: 16,
        reviewer_id: 1,
        listing_id: 1,
        rating: 1,
        body: 'Dog lost some hair! Not sure why. Be wary!',
        created_at: Tue, 5 Sep 2020 05:25:22 +6050,
        updated_at: Tue, 6 Sep 2020 12:22:31 +7231
      }
    }
    ui: {
      loading: true/false,
      modal: true/false
    }
    errors: {
      login: ["Incorrect username/password combination"],
      listForm: ["Please fill in all fields"]
    }
    session: {
      currentUserId: 26,
      currentUserBookings: [22, 38]
    }
  }
}
