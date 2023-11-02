```
type Anime {
    animeId: Int!
    name: String!
    imgUrl: String
    prefecture: [Prefecture!]!
}

extend type Query {
    allAnime: [Anime!]
    allAnimeByAnimeIds(animeIds: [Int!]): [Anime!]
}

type Country {
    countryId: Int!
    name: String!
    imgUrl: String!
}

type Gender {
    genderID: Int!
    gender: String!
}

type Guide {
    guideId: Int!
    name: String!
    age: Int
    favoriteCharacter: String
    genderId: Int!
    countryId: Int!
    gender: Gender
    country: Country
    guideImg: [GuideImg]
    contactAddress: [GuideContactAddress]
    anime: [Anime]
    prefecture: [Prefecture]
}

type GuideImg {
    guideImgId: Int!
    guideId: Int!
    imgUrl: String!
}

type GuideContactAddress {
    guideContactAddressId: Int!
    guideId: Int!
    address: String!
}

extend type Query {
    allGuideByAnimeIdsAndPrefectureIds(animeIds: [Int!], prefectureIds: [Int!]): [Guide!]
}

type Prefecture {
    prefectureId: Int!
    animeId: Int!
    name: String!
    spot: [Spot!]!
}

type Spot {
    spotId: Int!
    name: String!
    animeImgUrl: String
    realImgUrl: String
    address: String
```