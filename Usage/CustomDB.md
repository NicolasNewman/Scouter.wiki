# Customize Database Match Info

Every team has different data they want to collect, and to account for that, the database model can easily be changed to support each team's needs.

## Meerkat

Meerkat is designed to be a simple markup language that easily lets people without programming knowledge easily specify what information they want, which is then generated into the necessary code. Unfortunetly, it will not be available until the 1.0 release of Scouter

### Example Meerkat file

```
r1Hatch,number
r2Hatch,number
r3Hatch,number
r1Cargo,number
r2Cargo,number
r3Cargo,number
hab1,boolean
hab2,boolean
hab3,boolean
cCargo,number
cHatch,number
foul,number
techFoul,number
```

## Workaround

Since Meerkat is currently not developed yet, teams will need to make slight modification to the code in order to customize their stored information. Luckily, the changes are similar to what was shown for the example Meerkat file.

### Locating the app directory

The files that need to be modified can be found in the app's resource directory. On Windows, this will be: `C:\Users\{Username}\AppData\Local\Programs\scouter\resources`. On macOS, it can be found under `TODO: Test on a mac and find it's location`

### Making the changes

In the projects resource directory, there should be a folder called _server_ and _client_

#### matchModel.ts

In the Server directory, navigate to `server/src/models/matchModel.ts` and open the file. There should be a variable called _matchSchema_ that looks similar to this:

```ts
const matchSchema = new Schema({
  matchNumber: {
    type: Number,
    required: [true, "A match must have a number!"]
  },
  team: {
    type: ObjectId,
    ref: "Team"
  },
  csHatch: {
    type: Number
  },
  // Lots of other pre-defined information...
  habOne: {
    type: Boolean
  }
});
```

This object defines what statistics are held in the database. Each statistic you want to keep track of needs to be added in here.

> NOTE: The matchNumber and team property ARE REQUIRED in order for Scouter to work. Do not modify these. Everything else that is pre-defined can be removed.

Statistics can be added using the following format:

```
nameOfStatistic: {
  type: TypeOfTheStatistic
}
```

The type property must be one of the following: **Number**, **String**, **Boolean** (this is case sensitive). In order to decide which one to use, follow his simple flowchart:

- Is the statistic a number such as 2, -5, 3.14, or 100000?
  - Yes: Use Number
  - No: Can the statistic be described as yes/no, true/false, or 1/0? (such as did the robot reach hab level 1 in terms of Destination Deep Space)
    - Yes: Use Boolean
    - No: Use String (which is essentially a sequence of text, such as a sentence)

#### Examples

Here are a few examples:

If I want to store how many balls a robot placed on the 2nd level of a rocket ship, I could call it r2Ball and it's type would be Number.

```
r2Ball: {
  type: Number
}
```

If I want to store wheather or not a robot climbed the 2nd level of a platform, I could call it l2Platform and it's type would be Boolean. (this is a yes/no type statistic)

```
l2Platform: {
    type: Boolean
}
```

If I wanted to store any comments or observations the scout had while observing their robot, I could call it observations and it's type would be String.

```
observations: {
    type: String
}
```

Putting this all together, the final result would look like:

```ts
const matchSchema = new Schema({
  matchNumber: {
    type: Number,
    required: [true, "A match must have a number!"]
  },
  r2Ball: {
    type: Number
  },
  l2Platform: {
    type: Boolean
  },
  observations: {
    type: String
  }
});
```

Notice how each property for a statistic has a comma at the end (`},`) so long as it's not the last one in the list.
