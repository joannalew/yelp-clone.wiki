```js
{
   entities: {
      users: {
         1: {
            id: 1,
            first_name: 'joe',
            last_name: 'smith',
            password_digest: 'TWFuIGlzIGRpc3Rpbmd1aXNoZWQsIG5vdCB',
            email: 'joesmith@mail.com',
            zip_code: 90025
         }
      },
      businesses: {
         1: {
            id: 1,
            business_name: 'Cool Beans',
            address: '123 Null St',
            city: 'Neverland',
            state: 'NO',
            zip_code: 01101,
            price: 2,
         }
      },
      prices: {
         1: {
            id: 1,
            min_cost: 0,
            max_cost: 10,
         }
      },
      reviews: {
         1: {
            id: 1,
            body: 'Best soybeans in all of Neverland! Perfect spot for a quick bean lunch.',
            user_id: 1,
            business_id: 1
         }
      },
      categories: {
         1: {
            id: 1,
            cat_name: 'cafe'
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