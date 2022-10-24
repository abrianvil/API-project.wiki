{
  session:{...}
}


{
  spots: 
     all: [{spot obj}],
     one:{
         Owner: {...},
         SpotImages: [{…}],
         address: String,
         avgStarRating: INT,
         city: String,
         country: String,
         createdAt: DATE,
         description: String,
         firstName: String,
         id: INT,
         imgUrl: String,
         lastName: String,
         lat: INT,
         lng: INT,
         name: String,
         numReviews: INT,
         ownerId: INT,
         price: INT,
         state: String,
         updatedAt: DATE
         }
}


{
reviews:{
        spotReviews:[{...}],
        userReviews:not currently implemented
       }
}


//there is one slice of state for session, two slice of state for Spots(all,one) and reviews also have two slice of states(spot reviews, user reviews(to be implemented in the future))
const rootReducer = combineReducers({
    session: sessionReducer,
    spots:SpotsReducer,
    reviews:ReviewsReducer

});
