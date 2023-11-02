```
type Anime {
    animeId: Int!
    name: String!
    imgUrl: String
    prefecture:[Prefecture!]
}

extend type Query {
    animes: [Anime!]
    animesByAnimeIds(animeIds: [Int!]!): [Anime!]
    anime(animeId: Int!): Anime
}

type Country {
    countryId: Int!
    name: String!
    imgUrl: String
}

extend type Query {
    countries: [Country!]
    country(countryId: Int!): Country
}

type Gender {
    genderId: Int!
    gender: String!
}

extend type Query {
    genders: [Gender!]
    gender(genderId:Int!): Gender
}

type Guide {
    guideId: Int!
    name:String!
    age: Int!
    comment: String
    stance: String
    favoriteCharacter:String
    gender:Gender!
    country:Country!
}

extend type Query {
    guides: [Guide!]
    guide(guideId: Int!): Guide
    guideByAnimeIdsAndPrefectureIds(animeIds: [Int!], prefectureIds: [Int!]): [Guide!]
}

type Prefecture {
    prefectureId: Int!
    name: String!
    animeId: Int
    spot: [Spot!]
}

extend type Query {
    prefecture(prefectureId: Int!): Prefecture
    prefectures: [Prefecture!]
}

type Spot {
    spotId: Int!
    name: String!
    animeImgUrl: String
    realImgUrl: String
    address: String
}

extend type Query {
    spots: [Spot!]
    spot(spotId: Int!): Spot
}
```