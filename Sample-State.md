```js
{
  entities: {
    users: {
      1: {
        id: 1,
        fname: 'Chris',
        lname: 'Park',
        email: 'chris@gmail.com',
      },
      2: {
        id: 2,
        fname: 'Grace',
        lname: 'Park',
        email: 'grace@gmail.com',
      },
      3: {
        id: 3,
        fname: 'Young',
        lname: 'Park',
        email: 'young@gmail.com',
      },
      4: {
        id: 4,
        fname: 'Sarah',
        lname: 'Park',
        email: 'sarah@gmail.com',
      }
    },
    parks: {
      5: {
        id: 5,
        parkName: "Yellowstone National Park",
        description: "Yellowstone National Park is a nearly 3,500-sq.-mile wilderness recreation area atop a volcanic hot spot. Mostly in Wyoming, the park spreads into parts of Montana and Idaho too. Yellowstone features dramatic canyons, alpine rivers, lush forests, hot springs and gushing geysers, including its most famous, Old Faithful. It's also home to hundreds of animal species, including bears, wolves, bison, elk and antelope.",
        location: {
          latitude: 44.43580815217959,
          longitude: -110.585708418135
        }
      },
      6: {
        id: 6,
        parkName: "Sequoia National Park",
        description: "The beautiful Sequoia National Park features the tallest peak in the continental United States and the largest trees on the planet. Covering an impressive 404,063 acres, there is so much to explore including the Giant Forest. There you will find the world's largest tree, General Sherman, and many of the world's other largest trees. There are numerous caves, Mount Whitney, and the granite dome Moro Rock. ",
        location: {
          latitude: 34.30092759505728,
          longitude: -116.88648663999685
        }
      },
      8: {
        id: 8,
        parkName: "Yosemite National Park",
        description: "With over 3.5 million yearly visitors from throughout the world, the iconic Yosemite National Park is known for some of the most beautiful hikes and landscapes in the United States. There are over 800 miles of trails to explore through Yosemite Valley, Tuolumne Meadows, and Wawona. Yosemite has so much to see including the sequoias, the flower filed meadows and valleys left behind from the glaciers, the highest waterfall in the United States, and the spectacular Half Dome and El Capitan.",
        location: {
          latitude: 37.86559702438077,
          longitude: -119.53729265484318
        }
      }
    },
    trails: {
      1: {
        id: 1,
        trailName: "Grand Prismatic Hot Spring",
        description: "Grand Prismatic Hot Spring is a 1.5 mile heavily trafficked out and back trail located near Yellowstone National Park, Wyoming that features hot springs and is good for all skill levels. The trail is primarily used for walking and is best used from April until October.",
        location: {
          latitude: 44.51524969845739,
          longitude: -110.8331936026371
        },
        difficulty: "easy",
        parkId: 5
      },
      10: {
        id: 10,
        trailName: "Moro Rock Trail",
        description: "The Moro Rock Trail starts from the Moro Rock parking area, and traverses a narrow, steep ¼-mile staircase to the summit. Quickly you’ll see the Great Western Divide's peaks, the San Joaquin Valley, and wilderness to the east. The chain railings along the trail make it relatively safe, but watch out for small children. People with a fear of heights might not enjoy the steep drop-offs on either side of the trail.",
        location: {
          latitude: 36.54692851926823,
          longitude: -118.76552102577143
        },
        difficulty: "moderate",
        parkId: 6
      },
      15: {
        id: 15,
        trailName: "Vernal and Nevada Falls via Mist Trail",
        description: "Hike to two breathtaking waterfalls along some of Yosemite Valley's most popular hiking trails. If you only have time for one hike while in Yosemite look no further - the Mist Trail is the hike for you. It is no wonder why this trail is one of the most traveled in Yosemite National Park. You will hike so close to these two massive waterfalls that you may get wet from the trail. The best time to hike this trail is in Spring or early Summer, while the snow runoff is high and the falls are full of water.",
        location: {
          latitude: 37.74439169930915,
          longitude: -119.53364771335762
        },
        difficulty: "hard",
        parkId: 8
      }
    },
    reviews: {
      4: {
        id: 4,
        rating: 3,
        comments: "Yosemite is beautiful but this hike was just A-Okay. It feels like it's missing something but the trail itself was semi challenging which I enjoyed.",
        userId: 1,
        trailId: 15
      },
      7: {
        id: 7,
        rating: 5,
        comments: "Moro Rock Trail was one of the best trails that I've ever hiking in my life! It surprised me how well the trail exposed the amazing qualities of Sequoia National Park",
        userId: 3,
        trailId: 10
      },
      11: {
        id: 11,
        rating: 1,
        comments: "This trail was way too easy and extremely boring.",
        userId: 2,
        trailId: 1
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body cannot be blank"]
  },
  sesion: {currentUserId: 3}
}
```