```js
{
  entities: { 

    users: {
      1: {
        id: 1,
        email: "sanaany@io.com"
        profileIds: [1 , 2]
         }
      },
     profiles: {
       1: {
         id: 1,
         title: "moviesLover",
         listsIds: [1 , 2]
         },
       2: {
         id: 2,
         title: "family"
         listsIds: [3]
         }
       },
    videos: {
      1: {
        id: 1,
        title: "larceny",
        description: "some inmates break out of prison, but this one has to break in first", 
        type: "movie",
        year: 2017,
        rating: "TV-MA",
        length: 86,
        actorIds: [6, 7],
        generesIds: [3, 4]
        },
      2: {
        id: 2,
        title: "defenders",
        description: "Matt Murdock, Jessica Jones, Luke Cage and Danny Rand investigate criminals", 
        type: "episode in a show",
        year: 2017,
        rating: "TV-MA",
        length: 50,
        actorIds: [6, 7],
        generesIds: [3, 5]
        }
      }, 
    lists: {
      1: {
        id: 1,
        profileId:1
        videoIds: [1, 2]
        },  
      2: {
        id: 2,
        profileId:1
        videoIds: [1]
        }, 
      3: {
        id: 3,
        profileId:2,
        videoIds: [2]
        } 
      },
    actors: {
      6: {
        id: 6,
        name: "Dolph Lundgren",
        videoIds: [1, 2]   
        }, 
      7: {
        id: 7,
        name: "Finn Jones",
        videoIds: [1, 2] 
        }  
      },   
    genres: {
      3: {
        id: 3,
        name: "Action & Adventure",
        videoIds: [1, 2]   
        }, 
      4: {
        id: 4,
        name: "Gangster Movies",
        videoIds: [1] 
        }, 
      5: {
        id: 5,
        name: "Crime",
        videoIds: [1, 2] 
        }  
      }
    },
    ui: {
      loading: true/false
     },   
    errors: {
      login: ["Invalid credentials"]
    },
    session: { currentUserId: 1 }  
}
```