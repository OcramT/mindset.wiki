### Sorry, Rich. I have no clue what I'm doing here...
```{
  entities: {
    users: {
      1: {
        id: 1,
        username: "ocramT",
        email: "mtorre@gmail.com",
        myPackIds: [1, 4, 6, 7]
      },
      2: {
        id: 2,
        username: "aweil",
        email: "thegr8weil@earthlink.net",
        myPackIds: [10, 13, 16, 20, 5]
      },
    },
    articles: {
      5: {
        id: 5,
        title: "How to Be More Empathetic",
      },
      10: {
        id: 10,
        title: "Why Do I Wake up Tired?",
      }
    },
    meditations: {
      2: {
        id: 2,
        title: "Managing Anxiety",
        duration: "15",
        category: "Happiness",
        completed: true/false,
        userId: 1,
      },
      7: {
        title: "Coping With Cravings",
        duration: "20",
        category: "Health",
        completed: true/false,
        userId: 2,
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