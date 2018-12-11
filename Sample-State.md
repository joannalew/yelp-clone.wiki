```js
{
   entities: {
      users: {
         1: {
            id: 1,
            firstName: 'joe',
            lastName: 'smith',
            email: 'joesmith@mail.com',
            zipCode: '90025'
         }
      },
      businesses: {
         1: {
            id: 1,
            businessName: 'Cool Beans',
            address: '123 Null St',
            city: 'Neverland',
            state: 'NO',
            zipCode: '01010',
            longitude: 37.774929,
            latitude: -122.419418,
         }
      },
      reviews: {
         1: {
            id: 1,
            body: 'Best soybeans in all of Neverland! Perfect spot for a quick bean lunch.',
            rating: 5,
            userId: 1,
            businessId: 1
         }
      },
      categories: {
         1: {
            id: 1,
            categoryName: 'Cafes'
         },
         2: {
            id: 2,
            categoryName: 'Vegetarian'
         }
      },
      businessCategories: {
        1: {
           id: 1,
           businessId: 1,
           categoryId: 1
        },
        2: {
           id: 2,
           businessId: 1,
           categoryId: 2
        }
      }
   },

   session: {
      currentUser: 1
   },

   ui: {
      modalOpen: true
   },

   errors: {
      userErrors: ['Invalid username', 'Invalid password'],
      sessionErrors: ['Invalid credentials'],
      reviewErrors: ['Review body is required']
   }
}
```