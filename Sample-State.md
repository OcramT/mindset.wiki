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
        articleUrl: "https://www.mindset.com/articles/how-to-be-more-empathetic"       
      },
      10: {
        id: 10,
        title: "Why Do I Wake up Tired?",
        articleUrl: "https://www.headspace.com/sleep/why-do-i-wake-up-tired"
      }
    },
    meditations: {
      2: {
        id: 2,
        title: "Managing Anxiety",
        duration: "15",
        completed: true/false,
        userId: 1,
        meditationUrl: "https://my.headspace.com/play/13"       
      },
      7: {
        title: "Coping With Cravings",
        duration: "20",
        completed: true/false,
        userId: 2,
        meditationUrl: "https://my.headspace.com/packs/706"  
      }
    },
    Packs: {
      1: {
        meditationIds: [2, 4, 1, 5, 6]
      },
      2: {
        meditationIds: [8, 3, 12, 3, 7, 10, 9]
      },
  },
  errors: {
    login: ["Incorrect login information."],
  },
  session: { currentUserId: 2 }
}