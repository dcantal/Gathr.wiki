# Sample State

```js
{
  entities: {
     users: {
      14: {
        id: 14,
        username: "Ferne Wiggins",
        email: "fwiggins@gmail.com",
        bio: "Just a shy guy living in NYC",
        joined_groups: [1,4],
        organized_groups: [1],
        attending_events: [3,4],
        organized_events: [],
      },
      25: {
        id: 25,
        username: "Shania Buxton",
        email: "sbuxton@gmail.com",
        bio: "Just an outgoing girl living in NYC"
        joined_groups: [3,4],
        organized_groups: [4],
        attending_events: [4,7],
        organized_events: [4],   
      }
    }
     groups: {
      1: {
        id: 1,
        body: "#1 New York Shyness and Social Anxiety Meetup Group",
        hometown: "New York, NY",
        description: "Meet with other local people who suffer from shyness or social anxiety.",
        private: true,
        members: [2,4,5,9,14,20],
        organizers: [14,20]
      },
      2: {
        id: 1,
        body: "New York Entrepreneurs & Startup Network (NYESN)",
        hometown: "New York, NY",
        description: "You are here because you know this is the best time to start your own business!",
        private: false,
        members: [3,4,8,13,16],
        organizers: [8,13,16]
      },
      3: {
        id: 1,
        body: ""The New York City Digital Photography Meetup Group"",
        hometown: "New York, NY",
        description: "Photography enthusiast from beginner to expert. Let's go take pictures!",
        private: false,
        members: [1,5,9,15,17],
        organizers: [5]
      },
    },
     events: {
      1: {
        id: 1,
        group_id: 1
        name: "Central Park Walk",
        description: "Join for a group designed walking tour of Manhattan's largest park",
        start_time: 2019-03-22T14:30:00+04:00
        end_time: 2019-03-22T16:30:00+04:00
        latitude: 40.7829,
        longitude: 73.9654,
        private: true,
        attendees: [5,9,14,20],
        organizers: [14,20]
      },
      2: {
        id: 2,
        group_id: 2,
        name: "Tech & Startups Networking Party @ Elsie Rooftop",
        description: "Join us for a night of networking and drinks with the best entrepreneurs NYC has to offer!",
        start_time: 2019-03-22T17:30:00+04:00
        end_time: 2019-03-22T20:30:00+04:00
        latitude: 40.7541,
        longitude: 73.9869,
        private: false,
        attendees: [3,4,8,13,16],
        organizers: [8,13,16]
      },
      3: {
        id: 1,
        group_id: 3,
        name: "Tech & Startups Networking Party @ Elsie Rooftop",
        description: "Join us for a night of networking and drinks with the best entrepreneurs NYC has to offer!",
        start_time: 2019-03-29T14:00:00+04:00
        end_time: 2019-03-29T16:00:00+04:00
        latitude: 40.7401,
        longitude: 73.9977,
        private: false,
        members: [1,5,9,17],
        organizers: [5]
      },
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    signup: ["That email is already registered to a user"],
  },
  session: { currentUserId: 14 }
}
```