# Sample State

```js
{
entities: {
  users: {
    1: {
      id: 1,
      email: "danielliem49@gmail.com",
      first_name: "Daniel",
      last_name: "Liem",
      bio: "My first hike. Ready to get back into shape!"
    }
  },
  trails: {
    5: {
      id: 5,
      trail_name: "Gray Whale Cove Trail",
      latitude: 37.56,
      longitude: -122.51,       
      length: 2.2,       
      difficulty_level: "Easy",       
      elevation_gain: 269,       
      route_type: "Out & back",       
      estimated_time: "Est. 54m",       
      description: "Head out on this 2.2-mile out-and-back trail near Pacifica, California. Generally considered an easy route, it takes an average of 54 min to complete. This is a very popular area for birding, hiking, and running, so you'll likely encounter other people while exploring. The trail is open year-round and is beautiful to visit anytime. Dogs are welcome and may be off-leash in some areas.",       
      tags: "Pacifica Seaside",
      park_id: 10,
      photoUrls: ["sampleURL.com"]
    }
  },
  parks: {
    10: {
      id: 10,
      name: "Montara State Beach",
      latitude: 37.55,       
      longitude: -122.51,       
      contact: "650-726-8819",     
      description: "Montara State Beach is a popular location for visitors who can explore the beach tide pools or go surf fishing. The beach is bounded by low hills both to the north and south. Restaurants and grocery stores are nearby. Point Montara has a lighthouse that offers overnight accommodations. It is operated by Hostelling International, a non-profit group. Montara Mountain (also called McNee Ranch) is part of Montara State Beach. The mountain is a northern spur of the Santa Cruz Mountains and features the only undisturbed Coastal Mountain Habitat found over 100 miles of coastline. The beach is located eight miles north of Half Moon Bay and 20 miles south of San Francisco on Highway One. The day-use area is open from 8am to sunset. Dogs are permitted provided they are controlled with a leash of no more than six feet at all times. No beach fires are allowed.",       
      country: "United States",       
      state: "California"
    }
  },
  reviews: {
      1: {
         id: 1, 
         userId: 1,
         trail_id: 5,
         rating: 1.0,
         tag: "Hiking",
         description: "Nevermind.",
         date_hiked: 2023-2-20
        }
    }
  },
errors: {
   login: ["Incorrect username/password combination"],
  },
session: { curretnUserId: 1 }
}
```