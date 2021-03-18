
```{
  entities: {
    users: {
      1: {
        id: 1,
        username: "ocramT",
        email: "mtorre@gmail.com",
      },
      2: {
        id: 2,
        username: "aweil",
        email: "thegr8weil@earthlink.net",
      },
    },
    meditations: {
      2: {
        id: 2,
        title: "Managing Anxiety",
        duration: "15",
        category: "Happiness",
        completed: true/false,
      },
      7: {
        title: "Coping With Cravings",
        duration: "20",
        category: "Health",
        completed: true/false,
      }
    },
    packs: {
      1: {
        title: "Anxiety Pack",
        category: "Happiness",
        meditationIds: [2, 4, 1, 5, 6]
      },
      2: {
        title: "Basics 3",
        category: "Foundations",
        meditationIds: [8, 3, 12, 3, 7, 10, 9]
      },
  },
  errors: {
    login: ["Incorrect login information."],
  },
  session: { currentUserId: 2 }
}