{  
entities: {  
 * users: {  
  * * 1: {  
   * * * id: 1,  
   username: 'MichaelScott',  
   password_digest: 'a*&67645tpbr76tr78637np98ynrpo8pnry',  
   session_token: 'msmbkdkjxcvixijsijs',  
    wall: {  
     comments1: {  
      id: 1,  
      body: "",  
      commenter_id: 2,  
      commentee_id: 1,  
      },  
      comments2:{  
       id: 2,  
       body"",  
       commenter_id: 1,  
       commentee_id: 1,  
       response_to_id: 1  
      }  
     },  
    friends: [2, 3, 4, 5, 6],  
    comments: [2, 3]  
   },  
   * *  2: {  
    * * * id: 2,  
    username: 'Dwight_Shelford',  
    password_digest: 'fhansiyrnu&^876uayfoiutf',  
    session_token: 'uhdfnoingvlnda',  
    wall: {  
     comments3: {  
      id: 3,  
      body: "",  
      commenter_id: 1,  
      commentee_id: 2,  
       },  
      }  
      friends: [1, 13],  
      comments: [1]  
     }  
    },  
   * ui: {  
    loading: true/false  
   },  
   * errors: {  
    sign_up: ["Username can't be blank", "password must be more than 6 characters"],  
    login: ["incorrect username or password"],  
    comments: ["Comment can not be blank"]  
    },  
  *  session: {  
    current_user.id: x  
   }  
}
      
   