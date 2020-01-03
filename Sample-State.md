{
  entities: {
    users: {
      1: {
        id: 1,
        email: "sebastian.mendo@gmail.com",
        firstName: Sebastian,
        lastName: Mendo,
        phoneNumber: 4156404613,
        companyName: App Academy,
        jobTitle: Software Engineer,
        spaces: [1, 5]
      },
      5: {
        id: 5,
        email: "rafaelmendo@gmail.com",
        firstName: Rafael,
        lastName: Mendo,
        phoneNumber: 4443436600,
        companyName: Medical Center,
        jobTitle: Doctor,
        spaces: [2, 3]
      }
    },
    spaces: {
      1: {
        id: 1,
        hostId: 1,
        address: 'Union Street',
        unit: 815,
        city: San Francisco,
        state: California,
        title: 'Studio for meetings and photo shots',
        description: 'Lorem ipsum dolor sit amet consectetur adipisicing elit. Delectus 
                      voluptas magnam nobis quam asperiores ab atque. Deleniti eligendi a 
                      temporibus praesentium nobis totam? Praesentium tempora delectus, 
                      excepturi molestias eum modi!',
        squareFt: 200
      },
      2: {
        id: 2,
        hostId: 2,
        address: 'Union Street',
        unit: 915,
        city: San Francisco,
        state: California,
        title: 'Studio for meetings and photo shots',
        description: 'Lorem ipsum dolor sit amet consectetur adipisicing elit. Delectus 
                      voluptas magnam nobis quam asperiores ab atque. Deleniti eligendi a 
                      temporibus praesentium nobis totam? Praesentium tempora delectus, 
                      excepturi molestias eum modi!',
        squareFt: 200
      },
      3: {
        id: 3,
        hostId: 2,
        address: 'Union Street',
        unit: 710,
        city: San Francisco,
        state: California,
        title: 'Studio for meetings and photo shots',
        description: 'Lorem ipsum dolor sit amet consectetur adipisicing elit. Delectus 
                      voluptas magnam nobis quam asperiores ab atque. Deleniti eligendi a 
                      temporibus praesentium nobis totam? Praesentium tempora delectus, 
                      excepturi molestias eum modi!',
        squareFt: 200
      }
    },
  },
  errors: {
    login: ["Invalid credentials"],
    spacesForm: ["Complete the require information"]
  },
  session: { 
     currentUserId: 1 
  }
}
