#Synereo GLoSEval JSON API

This is the API used by the application UI and other clients to access GloSEval. It is stateful JSON API in the 
sense that sessions are created between the client application and the server and provides asynchronous data 
access in most cases. Long-polling (with ping and pong) mechanism is used to query the server. The following are 
covered in subsequent sections:

- [Semantic Levels](#semantics)
- [Query Model, Prolog, Datalog, and Labels](#query)
- [GLoSEval Message API](#foo)
- [Example Interactions](#interactions)
   
#<a name="semantics"></a>Semantic Levels
There are several layers of semantics and encoding in the Synereo architecture: Application level (such as that of Synereo Social), Agent Services, and SpecialK, as described in the following sections. 

## Synereo Social Application
This includes specific json encoding of post content text. 
For details, see the model objects in [Models.scala](https://github.com/LivelyGig/ProductWebUI/blob/synereo/shared/src/main/scala/shared/models/Models.scala). 

The stringified json is convention used by the Synereo Social application and for the application architecture detail visit [here](https://docs.google.com/document/d/10hPLNCCD20Im3D_zDi_GH7qqdYsLqAvBBRX-cV3pogE/edit).

## Agent Services

   This DSL introduces entities such as **Individual Agents** that are used to represent users in the applications.
  An Individual Agent may have one or more **Alias**es. The **Identity Alias** is a reserved alias used to store private information such as login credentials and the equivalent of a keyring of cryptographic private keys and public addresses (aka user wallet). 
  The *default alias* (not shown) is the user's default persona; a future feature will allow a user to have multiple personae, or profiles.  
  The default alias contains a profile image and other information.
    **Bi-Connection**s are a pair of relationships between two Individual Agents via their default aliases.  One of those may be a self-connection.
     **Posts** are created by an application in context of a bi-connection. For example, if Alice sends a post to Bob, the application will create a Post that is conceptually owned by the Connection from Alice to Bob.
    Posts can be optionally labeled.  **Label**s are prolog strings and enable subsequent search. An **AliasLabels** collection on the 'alias' alias contains a list of favorites, or private labels known to the user.
     
   The **OmniAgent** is a special type of Agent that knows how to communicate with an **OmniWallet** maintained by OmniCore. The OmniWallet contains a list of watch-only addresses of Individual Agents. Signed Transactions are created in this context. 

   The following simplified UML class diagram shows these conceptual classes and relationships.  
<!-- note, these images are from LucidChart, here: https://www.lucidchart.com/documents/edit/03fbe894-2016-4762-ad5a-06f24830bb5b?shared=true&  
-->
<img src="https://www.lucidchart.com/publicSegments/view/5f0acfa4-4ccb-4006-a2d1-c713f97d1cae/image.jpeg" width="100%">

## SpecialK  

   SpecialK is a set of data layer abstractions that store the Agent Service and other data in a decentralized Key-Value Database (KVDB).
   These are lower-level **Document**s, containing composite **Key**s. A given Key may cointain another **Key Value** or a **Pointer Value** referencing "content" **Value Value**.
<img src="https://www.lucidchart.com/publicSegments/view/2f51c700-c8ea-4933-bf61-026064f6219c/image.jpeg" width="70%">

The mapping of the Agent Services semantic model onto the SpecialK semantics or onto the MongoDB database is beyond the scope of this document.

#<a name="query"></a>Query Model, Prolog, Datalog, and Labels
Labels are prolog expressions created to enable future search and support both Conjunctive (i.e., AND) and Disjunctive (i.e., OR) 
semantics operator. However, in the context of Streams, it might mean different semantics than the more familiar database AND and OR. The 
operators are "all", "each" and "any". Currently, "not" operator is not supported in feedExpr. The behavior during data store and during 
quering are: 

For creating content:

- all:  A single post with all of the specified labels present.  
- each:  A separate post for each label specified.      

For a feedExpr:
- all:  all of the specified labels needs to be present on a particular post, in order to return a post. // a “product”
- each:  each of the specified labels needs to be present on a particular post, in order to return a post. // a “sum”
- any: at least one of the labels needs to be present, in order to return a post. // a “sum”

The primary example is labeling of posts, using the **evalSubscribeRequest ... insertContent** message pattern. 
The queries, or subscriptions, are created using an **evalSubscribeRequest ... evalExpr** message pattern. 
There is an aliasLabels collection of labels owned by a given Alias.

Expected results for labels on posts and queries based on prolog can found 
[here](https://docs.google.com/document/d/1DXx_WsBgjwUWi6188jEnrlgNKYbCjQPda5a42nxqZ4M/edit). 
Examples of labels are in the subsequent sessions.

# <a name="foo"></a> GLoSEval Message API
The following sections describe the messages related to Sessions, Agents, Aliases, Connectons, and the applicaiton-level DSL.

See also msgType values on the API endpoint for GlosEval,  near line 217 of [EvaluatorService.scala](https://github.com/synereo/gloseval/blob/master/src/main/scala/com/biosimilarity/evaluator/spray/EvaluatorService.scala#L217).
  See also the implementation handler methods for these in [EvalHandler.scala](https://github.com/synereo/gloseval/blob/master/src/main/scala/com/biosimilarity/evaluator/spray/EvalHandler.scala") and for definition see [api.scala](https://github.com/synereo/synereo/blob/staging/gloseval/src/main/scala/com/biosimilarity/evaluator/api/api.scala).

## Methods on Sessions
### Ping and pong
- `sessionPing(sessionURI: URI)`
- `sessionPong(sessionURI: URI)`
- `versionInfoRequest`
- `spawnSessionRequest`

## Methods on Agents
### createAgent
- `createAgentRequest(authType: String, authValue: String)`
  - `authType == "password"` (case-insensitive)
- `createAgentError(reason: String)`
  - returned synchronously
- `createAgentResponse(agentURI: URI)`
  - returned synchronously

### initializeSession
- `initializeSessionRequest(agentURI: URI)`
- `initializeSessionError(agentURI: URI, reason: String)`
  - returned synchronously
- `initializeSessionResponse(sessionURI: URI)`
  - returned synchronously
- `getConnectionProfiles`
  - returns list of connections and related information

### External identities
#### addAgentExternalIdentity
- `addAgentExternalIdentityRequest(sessionURI: URI, id: ID)`
  - `ID(idType: IDType, idValue: String)`
    - `IDType = Email`
  - We only support adding one identity per message because of need for confirmation
- `addAgentExternalIdentityError(sessionURI: URI, reason: String)`
- `addAgentExternalIdentityWaiting(sessionURI: URI)`
- `addAgentExternalIdentityToken(sessionURI: URI, token: String)`
- `addAgentExternalIdentityResponse(sessionURI: URI)`

#### removeAgentExternalIdentities
- `removeAgentExternalIdentitiesRequest(sessionURI: URI, ids: List[ID])`
- `removeAgentExternalIdentitiesError(sessionURI: URI, reason: String)`
- `removeAgentExternalIdentitiesResponse(sessionURI: URI)`

#### getAgentExternalIdentities
- `getAgentExternalIdentitiesRequest(sessionURI: URI, idType: IDType)`
  - One value of `IDType` is `ANY`
- `getAgentExternalIdentitiesError(sessionURI: URI, reason: String)`
- `getAgentExternalIdentitiesResponse(sessionURI: URI, ids: List[ID])`

### Aliases
#### addAgentAliases
- `addAgentAliasesRequest(sessionURI: URI, aliases: List[Alias])`
  - `Alias = String`
- `addAgentAliasesError(sessionURI: URI, reason: String)`
- `addAgentAliasesResponse(sessionURI: URI)`

#### removeAgentAliases
- `removeAgentAliasesRequest(sessionURI: URI, aliases: List[Alias])`
- `removeAgentAliasesError(sessionURI: URI, reason: String)`
- `removeAgentAliasesResponse(sessionURI: URI)`

#### getAgentAliases
- `getAgentAliasesRequest(sessionURI: URI)`
- `getAgentAliasesError(sessionURI: URI, reason: String)`
- `getAgentAliasesResponse(sessionURI: URI, aliases: List[Alias])`

#### getDefaultAlias
- `getDefaultAliasRequest(sessionURI: URI)`
- `getDefaultAliasError(sessionURI: URI, reason: String)`
- `getDefaultAliasResponse(sessionURI: URI, alias: Alias)`

#### setDefaultAlias
- `setDefaultAliasRequest(sessionURI: URI, alias: Alias)`
- `setDefaultAliasError(sessionURI: URI, reason: String)`
- `setDefaultAliasResponse(sessionURI: URI)`

## Methods on Aliases
### External identities
#### addAliasExternalIdentities
- `addAliasExternalIdentitiesRequest(sessionURI: URI, alias: Alias, ids: List[ID])`
  - Only ids already on the agent are allowed
- `addAliasExternalIdentitiesError(sessionURI: URI, reason: String)`
- `addAliasExternalIdentitiesResponse(sessionURI: URI)`

#### removeAliasExternalIdentities
- `removeAliasExternalIdentitiesRequest(sessionURI: URI, alias: Alias, ids: List[ID])`
- `removeAliasExternalIdentitiesError(sessionURI: URI, reason: String)`
- `removeAliasExternalIdentitiesResponse(sessionURI: URI)`

#### getAliasExternalIdentities
- `getAliasExternalIdentitiesRequest(sessionURI: URI, alias: Alias, idType: IDType)`
  - One value of `IDType` is `ANY`
- `getAliasExternalIdentitiesError(sessionURI: URI, reason: String)`
- `getAliasExternalIdentitiesResponse(sessionURI: URI, ids: List[(IDType, String)])`

#### setAliasDefaultExternalIdentity
- `setAliasDefaultExternalIdentityRequest(sessionURI: URI, alias: Alias, id: ID)`
- `setAliasDefaultExternalIdentityError(sessionURI: URI, reason: String)`
- `setAliasDefaultExternalIdentityResponse(sessionURI: URI)`

### Connections
#### addAliasConnections
- `addAliasConnectionsRequest(sessionURI: URI, alias: Alias, cnxns: List[Cnxn])`
  - `Cnxn = (URI, FlatTerm, URI)`
- `addAliasConnectionsError(sessionURI: URI, reason: String)`
- `addAliasConnectionsResponse(sessionURI: URI)`

#### removeAliasConnections
- `removeAliasConnectionsRequest(sessionURI: URI, alias: Alias, cnxns: List[Cnxn])`
- `removeAliasConnectionsError(sessionURI: URI, reason: String)`
- `removeAliasConnectionsResponse(sessionURI: URI)`

#### getAliasConnections
- `getAliasConnectionsRequest(sessionURI: URI, alias: Alias)`
- `getAliasConnectionsError(sessionURI: URI, reason: String)`
- `getAliasConnectionsResponse(sessionURI: URI, cnxns: List[Cnxn])`

#### setAliasDefaultConnection
- `setAliasDefaultConnectionRequest(sessionURI: URI, alias: Alias, cnxn: Cnxn)`
- `setAliasDefaultConnectionError(sessionURI: URI, reason: String)`
- `setAliasDefaultConnectionResponse(sessionURI: URI)`

### Labels
#### addAliasLabels
- `addAliasLabelsRequest(sessionURI: URI, alias: Alias, Labels: List[Label])`
  - `Label = String`
- `addAliasLabelsError(sessionURI: URI, reason: String)`
- `addAliasLabelsResponse(sessionURI: URI)`

#### updateAliasLabels
- `updateAliasLabelsRequest(sessionURI: URI, alias: Alias, Labels: List[Label])`
- `updateAliasLabelsError(sessionURI: URI, reason: String)`
- `updateAliasLabelsResponse(sessionURI: URI)`

#### getAliasLabels
- `getAliasLabelsRequest(sessionURI: URI, alias: Alias)`
- `getAliasLabelsError(sessionURI: URI, reason: String)`
- `getAliasLabelsResponse(sessionURI: URI, Labels: List[Labels])`

#### setAliasDefaultLabel
- `setAliasDefaultLabelRequest(sessionURI: URI, alias: Alias, Label: Label)`
- `setAliasDefaultLabelError(sessionURI: URI, reason: String)`
- `setAliasDefaultLabelResponse(sessionURI: URI)`

#### getAliasDefaultLabel
- `getAliasDefaultLabelRequest(sessionURI: URI, alias: Alias)`
- `getAliasDefaultLabelError(sessionURI: URI, reason: String)`
- `getAliasDefaultLabelResponse(sessionURI: URI, Label: Label)`

### DSL
#### evalSubscribe
- `evalSubscribeRequest(sessionURI: URI, expression: GloSExpr)`
  - `GlosExpr =`
    - `InsertContent(Labels: List[Label], cnxns: List[Cnxn], value: Value)`
      - `Value = String`
    - `FeedExpr(Labels: List[Label], cnxns: List[Cnxn])`
    - `ScoreExpr(Labels: List[Label], cnxns: List[Cnxn], staff: Staff`
      - `Staff =`
        - `List[Cnxn]`
        - `List[Label]`
- `evalSubscribeError(sessionURI: URI, reason: String)`
- `evalSubscribeResponse(sessionURI: URI, values: List[Value])`
- Can we know when we are done to send back an `evalSubscribeComplete`?

#### evalSubscribeCancel
- `evalSubscribeCancelRequest(sessionURI: URI)`
- `evalSubscribeCancelError(sessionURI: URI, reason: String)`
- `evalSubscribeCancelResponse(sessionURI: URI)`

#<a name="interactions"></a>Example Interactions
Note, the shape of some messages have changed since the Splisious UI was maintained. 

## New User
Note, this section needs to be implemented to reflect SRP.  The application creates a user via a sequence of POSTs and RESPONSEs from the user, which includes confirming with a token sent to the new user's email.

**createUserRequest**

*POST*

~~~~
{
  "msgType":"createUserRequest","content":
  {"email":"nirvanic1@mailinator.com","password":"1","jsonBlob":{"name":"Nirvanic1"},"createBTCWallet":true}
}
~~~~

*RESPONSE*

~~~~
{
  "msgType":"createUserWaiting","content":{}
}
~~~~

**confirmEmailToken**
After the user receives the token, he enters that into the application.

*POST*
   
~~~~
{
  "msgType":"confirmEmailToken","content":{
    "token":"b08353e9"
  }
}
~~~~

*RESPONSE*

~~~~
{
  "msgType":"createUserResponse","content":{
    "agentURI":"agent://cap/0e65bd3a974ed1d7c195f94055c93537827f6ef75de5c8"
  }
}
~~~~

## Log In
**initializeSessionRequest**

*POST*

~~~~
{
  "msgType":"initializeSessionRequest","content":{
    "agentURI":"agent://email/nirvanic1@mailinator.com?password=1"
    }
}
~~~~

*RESPONSE*

 ~~~~
{
  "msgType": "initializeSessionResponse",
  "content": {
     "sessionURI": "agent-session://0e65bd3a974ed1d7c195f94055c93537827f/4645d94c58d5f0b0f413831689eda58d23e27fcdfefe3306ff5d3458a45eed76",
     "listOfAliases": ["alias",”redmond”,”issaquah”],
     "defaultAlias": "issaquah",
     "listOfLabels": [“AL1”....”Earth”],
     "listOfConnections": [{
       "source": "alias://0e65bd3a974ed1d7c195f94055c93537827f/issaquah",
       "label": "f0186f0d-c862-4ee3-9c09-b850a9d745a7",
       "target": "alias://ff5136ad023a66644c4f4a8e2a495bb34689/seattle"
     }],
     "lastActiveLabel": "",
     "jsonBlob": {
       "name": "Nirvanic1"
     }
   }
 }
 ~~~~

*POST*

~~~~
{
  "msgType":"sessionPing","content":{
    "sessionURI":"agent-session://0e65bd3a974ed1d7c195f94055c93537827f/4645d94c58d5f0b0f413831689eda58d23e27fcdfefe3306ff5d3458a45eed76"
    }
}
~~~~


*RESPONSE* (after SessionPing)

There will be many of these. One is shown below:
~~~~
[{
  "msgType": "connectionProfileResponse",
  "content": {
    "sessionURI": "agent-session://0e65bd3a974ed1d7c195f94055c93537827f/4645d94c58d5f0b0f413831689eda58d23e27fcdfefe3306ff5d3458a45eed76",
    "connection": {
      "source": "alias://0e65bd3a974ed1d7c195f94055c93537827f/alias",
      "label": "f0186f0d-c862-4ee3-9c09-b850a9d745a7",
      "target": "alias://ff5136ad023a66644c4f4a8e2a495bb34689/alias"
    },
    "jsonBlob": "{\"name\":\"Queen Splicious\",\"imgSrc\":\"data:image/png;base64,AABBCC. . . .AABJRU5ErkJggg==\"}"
  }
}]
~~~~
## Set Profile Picture
... and other identity alias properties

**updateUserReqeust**

*POST*
~~~~
{
  "msgType": "updateUserRequest",
  "content": {
    "sessionURI": "agent-session://0e65bd3a974ed1d7c195f94055c93537827f/4645d94c58d5f0b0f413831689eda58d23e27fcdfefe3306ff5d3458a45eed76",
    "jsonBlob": {
      "name": "Nirvanic1",
      "imgSrc": "data:image/jpeg;base64,/9j/4AAQS. . .//Z"
    }
  }
}
~~~~
*RESPONSE*

~~~~
OK
~~~~

## Send a Post

**evalSubscribeRequest ... insertContent**

*POST*

~~~~
{
  "msgType": "evalSubscribeRequest",
  "content": {
    "sessionURI": "agent-session://0e65bd3a974ed1d7c195f94055c93537827f/4645d94c58d5f0b0f413831689eda58d23e27fcdfefe3306ff5d3458a45eed76",
    "expression": {
      "msgType": "insertContent",
      "content": {
        "cnxns": [{
          "source": "agent://0e65bd3a974ed1d7c195f94055c93537827f",
          "target": "agent://0e65bd3a974ed1d7c195f94055c93537827f",
          "label": "alias"
        }, {
          "source": "alias://0e65bd3a974ed1d7c195f94055c93537827f/alias",
          "target": "alias://ff5136ad023a66644c4f4a8e2a495bb34689/alias",
          "label": "f0186f0d-c862-4ee3-9c09-b850a9d745a7"
        }],
        "label": "",
        "value": "{\"uid\":\"C40LUwLEBixsz1srZGs9IBGznmmvXq9C\",\"type\":\"TEXT\",\"created\":\"2015-12-05 20:31:57\",\"modified\":\"2015-12-05 20:31:57\",\"labels\":[],\"connections\":[{\"source\":\"alias://0e65bd3a974ed1d7c195f94055c93537827f/alias\",\"target\":\"alias://ff5136ad023a66644c4f4a8e2a495bb34689/alias\",\"label\":\"f0186f0d-c862-4ee3-9c09-b850a9d745a7\"}],\"text\":\"some text\"}",
        "uid": "C40LUwLEBixsz1srZGs9IBGznmmvXq9C"
      }
    }
  }
}
~~~~
*RESPONSE*

~~~~
OK
~~~~

Then on the next sessionPing:

*POST*

~~~~
{
  "msgType":"sessionPing","content":{
    "sessionURI":"agent-session://0e65bd3a974ed1d7c195f94055c93537827f/4645d94c58d5f0b0f413831689eda58d23e27fcdfefe3306ff5d3458a45eed76"
    }
}
~~~~

*RESPONSE*

~~~~
[{
  "msgType":"evalComplete","content":{
    "sessionURI":"agent-session://0e65bd3a974ed1d7c195f94055c93537827f/4645d94c58d5f0b0f413831689eda58d23e27fcdfefe3306ff5d3458a45eed76","pageOfPosts":[]
    }
}]
~~~~

##evalSubscribeRequest ... insertContent (labeled)

*POST*
~~~~
{
  "msgType": "evalSubscribeRequest",
  "content": {
    "sessionURI": "agent-session://ff5136ad023a66644c4f4a8e2a495bb34689/f1eb3328a2ee1bfd60f819df5d7193935976708d82d7ae3d33ade16743a6aabb",
    "expression": {
      "msgType": "insertContent",
      "content": {
        "cnxns": [{
          "source": "agent://ff5136ad023a66644c4f4a8e2a495bb34689",
          "target": "agent://ff5136ad023a66644c4f4a8e2a495bb34689",
          "label": "alias"
        }, {
          "source": "alias://ff5136ad023a66644c4f4a8e2a495bb34689/alias",
          "target": "alias://727587f490da782f52bb9bf4b837f22519aa/alias",
          "label": "9d1a7bf3-2a27-4bf0-896e-3a5a32c6f6a4"
        }],
        "label": "each([Bitcoin],[Ethereum])",
        "value": "{\"uid\":\"CVjYQsWtOuZZhlfJOuUnzVH1I7y2R8x5\",\"type\":\"TEXT\",\"created\":\"2016-04-18 21:23:53\",\"modified\":\"2016-04-18 21:23:53\",\"labels\":[{\"text\":\"Bitcoin\",\"color\":\"#CC5C64\",\"imgSrc\":\"\"},{\"text\":\"Ethereum\",\"color\":\"#5CCC8C\",\"imgSrc\":\"\"}],\"connections\":[{\"source\":\"alias://ff5136ad023a66644c4f4a8e2a495bb34689/alias\",\"target\":\"alias://727587f490da782f52bb9bf4b837f22519aa/alias\",\"label\":\"9d1a7bf3-2a27-4bf0-896e-3a5a32c6f6a4\"}],\"text\":\"Hi C, from your sweetheart Splicious\"}",
        "uid": "CVjYQsWtOuZZhlfJOuUnzVH1I7y2R8x5"
      }
    }
  }
}
~~~~

##Send a file
**evalSubscribeRequest**

*POST*

~~~~
{
  "msgType": "evalSubscribeRequest",
  "content": {
    "sessionURI": "agent-session://ff5136ad023a66644c4f4a8e2a495bb34689/b6065dd2ece4b78f01414999dc3e543663e84cc6b3b2a835fb14ad122d8426eb",
    "expression": {
      "msgType": "insertContent",
      "content": {
        "cnxns": [{
          "source": "agent://ff5136ad023a66644c4f4a8e2a495bb34689",
          "target": "agent://ff5136ad023a66644c4f4a8e2a495bb34689",
          "label": "alias"
        }, {
          "source": "alias://ff5136ad023a66644c4f4a8e2a495bb34689/alias",
          "target": "alias://81a12d95314944982caa6b676fa27c2ad033/alias",
          "label": "ef493ac4-ff3f-4fa9-a6f1-de3d34d86976"
        }],
        "label": "",
        "value": "{\"uid\":\"rQNTv7uDv2vaVSzHxmGVtXS6zWax0J2O\",\"type\":\"IMAGE\",\"created\":\"2016-05-22 14:21:14\",\"modified\":\"2016-05-22 14:21:14\",\"labels\":[],\"connections\":[{\"source\":\"alias://ff5136ad023a66644c4f4a8e2a495bb34689/alias\",\"target\":\"alias://81a12d95314944982caa6b676fa27c2ad033/alias\",\"label\":\"ef493ac4-ff3f-4fa9-a6f1-de3d34d86976\"}],\"text\":\"data:image/jpeg;base64,/9j/4...2Q==\"}",
        "uid": "rQNTv7uDv2vaVSzHxmGVtXS6zWax0J2O"
      }
    }
  }
}
~~~~

##Query for Posts

**evaluSubscribeRequest ... feedExpr**

*POST*
~~~~
{
  "msgType": "evalSubscribeRequest",
  "content": {
    "sessionURI": "agent-session://0e65bd3a974ed1d7c195f94055c93537827f/4645d94c58d5f0b0f413831689eda58d23e27fcdfefe3306ff5d3458a45eed76",
    "expression": {
      "msgType": "feedExpr",
      "content": {
        "cnxns": [{
          "source": "agent://0e65bd3a974ed1d7c195f94055c93537827f",
          "target": "agent://0e65bd3a974ed1d7c195f94055c93537827f",
          "label": "alias"
        }, {
          "source": "alias://0e65bd3a974ed1d7c195f94055c93537827f/alias",
          "target": "alias://ff5136ad023a66644c4f4a8e2a495bb34689/alias",
          "label": "f0186f0d-c862-4ee3-9c09-b850a9d745a7"
        }],
        "label": "any()"
      }
    }
  }
}
~~~~
*RESPONSE* (after pingRequest)
~~~~
[{
  "msgType": "evalSubscribeResponse",
  "content": {
    "sessionURI": "agent-session://0e65bd3a974ed1d7c195f94055c93537827f/4645d94c58d5f0b0f413831689eda58d23e27fcdfefe3306ff5d3458a45eed76",
    "pageOfPosts": ["{\"uid\":\"GjX9GRXxbG8Z9Y9WE4Kvp5gJJlPudPb5\",\"type\":\"TEXT\",\"created\":\"2015-12-05 20:21:04\",\"modified\":\"2015-12-05 20:21:04\",\"labels\":[],\"connections\":[{\"source\":\"alias://0e65bd3a974ed1d7c195f94055c93537827f/alias\",\"target\":\"alias://ff5136ad023a66644c4f4a8e2a495bb34689/alias\",\"label\":\"f0186f0d-c862-4ee3-9c09-b850a9d745a7\"}],\"text\":\"some content\"}"],
    "connection": {
      "source": "agent://0e65bd3a974ed1d7c195f94055c93537827f",
      "label": "alias",
      "target": "agent://0e65bd3a974ed1d7c195f94055c93537827f"
    },
    "filter": "all([])"
  }
}, {
  "msgType": "evalSubscribeResponse",
  "content": {
    "sessionURI": "agent-session://0e65bd3a974ed1d7c195f94055c93537827f/4645d94c58d5f0b0f413831689eda58d23e27fcdfefe3306ff5d3458a45eed76",
    "pageOfPosts": ["{\"uid\":\"zRVLD14UvEyvYfsMNYzsk75df7PN2wbl\",\"type\":\"TEXT\",\"created\":\"2015-12-05 20:37:21\",\"modified\":\"2015-12-05 20:37:21\",\"labels\":[],\"connections\":[{\"source\":\"alias://ff5136ad023a66644c4f4a8e2a495bb34689/alias\",\"target\":\"alias://0e65bd3a974ed1d7c195f94055c93537827f/alias\",\"label\":\"f0186f0d-c862-4ee3-9c09-b850a9d745a7\"}],\"text\":\"Hi Nirvanic1!\"}"],
    "connection": {
      "source": "alias://ff5136ad023a66644c4f4a8e2a495bb34689/alias",
      "label": "f0186f0d-c862-4ee3-9c09-b850a9d745a7",
      "target": "alias://0e65bd3a974ed1d7c195f94055c93537827f/alias"
    },
    "filter": "all([])"
  }
}]
~~~~

##evalSubscribeRequest ... feedExpr with label expression
Here is a POST that shows a query that includes either label x or y.
~~~~
{
  "msgType": "evalSubscribeRequest",
  "content": {
    "sessionURI": "agent-session://ff5136ad023a66644c4f4a8e2a495bb34689/89bf12ee4b0ce49edf2ff62813b31588a255ea7354b7d6f9d439e375f6affda1",
    "expression": {
      "msgType": "feedExpr",
      "content": {
        "cnxns": [{
          "source": "agent://ff5136ad023a66644c4f4a8e2a495bb34689",
          "target": "agent://ff5136ad023a66644c4f4a8e2a495bb34689",
          "label": "alias"
        }],
        "label": "any([x],[y])"
      }
    }
  }
}
~~~~

##Create an alias label
**updateAliasLabelsRequest**

In the following POST (and subsequent response on the next sessionPing), notice the new label along with all the existing labels are sent.

*POST*

~~~~
{
  "msgType": "updateAliasLabelsRequest",
  "content": {
    "sessionURI": "agent-session://ff5136ad023a66644c4f4a8e2a495bb34689/8187d2d0309b733a6664081bb3b7058052ca5f91341aea34d6fdc88e2c114d7d",
    "labels": ["node(text(\"RocketHub\"),display(color(\"#5C9BCC\"),image(\"\")),progeny(leaf(text(\"Testimonial\"),display(color(\"#CC5C64\"),image(\"\"))),leaf(text(\"Ask\"),display(color(\"#5CCC8C\"),image(\"\"))),leaf(text(\"WhatIsSplicious\"),display(color(\"#5C64CC\"),image(\"\")))))", "leaf(text(\"PopularLabels\"),display(color(\"#5C9BCC\"),image(\"\")))", "leaf(text(\"Splicious\"),display(color(\"#CC5C64\"),image(\"\")))", "leaf(text(\"Synereo\"),display(color(\"#C45CCC\"),image(\"\")))", "leaf(text(\"VancouverDecentral\"),display(color(\"#E9CEB9\"),image(\"\")))", "leaf(text(\"Crowdsale2Pt0\"),display(color(\"#CC5C64\"),image(\"\")))", "leaf(text(\"LivelyGig\"),display(color(\"#5C9BCC\"),image(\"\")))"],
    "alias": "alias"
  }
}
~~~~

*RESPONSE*
~~~~
[{
  "msgType":"updateAliasLabelsResponse","content":{"sessionURI":"agent-session://ff5136ad023a66644c4f4a8e2a495bb34689/8187d2d0309b733a6664081bb3b7058052ca5f91341aea34d6fdc88e2c114d7d"}
}]
~~~~

##Send a label
**evalSubscribeRequest ... insertContent** (with Splicious-specific content for label)
~~~~
{
  "msgType": "evalSubscribeRequest",
  "content": {
    "sessionURI": "agent-session://ff5136ad023a66644c4f4a8e2a495bb34689/89bf12ee4b0ce49edf2ff62813b31588a255ea7354b7d6f9d439e375f6affda1",
    "expression": {
      "msgType": "insertContent",
      "content": {
        "cnxns": [{
          "source": "agent://ff5136ad023a66644c4f4a8e2a495bb34689",
          "target": "agent://ff5136ad023a66644c4f4a8e2a495bb34689",
          "label": "alias"
        }, {
          "source": "alias://ff5136ad023a66644c4f4a8e2a495bb34689/alias",
          "target": "alias://c55125a007296cd1aac2c8039ec2fe5a95fe/alias",
          "label": "d226a194-608a-402d-9847-7eb7406681a8"
        }],
        "label": "",
        "value": "{\"uid\":\"VMYaZda2N6YIRCeaLEq7052zLpTmSZmZ\",\"type\":\"LABEL\",\"created\":\"2015-12-11 19:24:14\",\"modified\":\"2015-12-11 19:24:14\",\"labels\":[],\"connections\":[{\"source\":\"alias://ff5136ad023a66644c4f4a8e2a495bb34689/alias\",\"target\":\"alias://c55125a007296cd1aac2c8039ec2fe5a95fe/alias\",\"label\":\"d226a194-608a-402d-9847-7eb7406681a8\"}],\"text\":\"all(leaf(text(\\\"x\\\"),display(color(\\\"#5CCCC4\\\"),image(\\\"\\\"))))\"}",
        "uid": "VMYaZda2N6YIRCeaLEq7052zLpTmSZmZ"
      }
    }
  }
}
~~~~

##Create a connection
**beginIntroductionRequest**

*POST*
~~~~
{
  "msgType": "beginIntroductionRequest",
  "content": {
    "sessionURI": "agent-session://3285b041b8d679375c748b853851bb270234/f32d008475ecbc3db21ec11930cf69ec4b2ffa5a3d8c2af95b66b6b697be7251",
    "alias": "alias",
    "aConnection": {
      "source": "alias://3285b041b8d679375c748b853851bb270234/alias",
      "target": "alias://5f7a5575ec2a6608daadfd72b18127409ffb/alias",
      "label": "2215b0d8-b46d-4fd5-9abb-8f56b24dd06c"
    },
    "bConnection": {
      "source": "alias://3285b041b8d679375c748b853851bb270234/alias",
      "target": "alias://34bb3ca681655ef43830476f1ef4ffa84dad/alias",
      "label": "daacd004-7bbd-40a8-8cf7-85d69b716e80"
    },
    "aMessage": "Hi Pam Bennett &  LivelyGig,\nHere's an introduction for the two of you to connect.\nwith love,\nNode5 admin",
    "bMessage": "Hi Pam Bennett &  LivelyGig,\nHere's an introduction for the two of you to connect.\nwith love,\nNode5 admin"
  }
}
~~~~

*RESPONSE* (after some pings)
~~~~
[{
  "msgType": "beginIntroductionResponse",
  "content": {
    "sessionURI": "agent-session://3285b041b8d679375c748b853851bb270234/f32d008475ecbc3db21ec11930cf69ec4b2ffa5a3d8c2af95b66b6b697be7251"
  }
}]
~~~~

Note, in the UI (At this point, the two users represented by aConnection and bConnection will receive invitations in their UI. A “red” notification with numbers will show up on the user screen as shown below.   Each of them will have to accept the invitation, and then their agent-agent connection will be created.

NOTE: This is sequential request acceptance process i.e. one user must accept the invitation before second user will see the invitation. The Splicious UI and/or server are unreliable or very slow (many minutes) in this area.

After the user accepts the introduction:

*SEND*
~~~~
{
  "msgType": "introductionConfirmationRequest",
  "content": {
    "sessionURI": "agent-session://e4d9f6366281733542dfc40ad3d8f0f3168d/5f7000c2a6e8312ee38bd2b41ccc18e9f6edc2d3fde6995e58e142bb49601e58",
    "alias": "alias",
    "introSessionId": "e3369c95-3da0-40df-81ac-4b51460ca6f2",
    "correlationId": "1455ee07-8ee5-4c12-92b3-2d6d0d1820e4",
    "accepted": true
  }
}
~~~~

*RESPONSE*
~~~~
[{
  "msgType": "introductionConfirmationResponse",
  "content": {
    "sessionURI": "agent-session://e4d9f6366281733542dfc40ad3d8f0f3168d/5f7000c2a6e8312ee38bd2b41ccc18e9f6edc2d3fde6995e58e142bb49601e58"
  }
}]
~~~~

*RESPONSE* (after both users accept, and after some PINGs)
~~~~
[{
  "msgType": "introductionNotification",
  "content": {
    "introSessionId": "e3369c95-3da0-40df-81ac-4b51460ca6f2",
    "correlationId": "1455ee07-8ee5-4c12-92b3-2d6d0d1820e4",
    "connection": {
      "source": "alias://e4d9f6366281733542dfc40ad3d8f0f3168d/alias",
      "label": "d15f79e4-19fa-4843-9f64-51abe7be36ca",
      "target": "alias://81a12d95314944982caa6b676fa27c2ad033/alias"
    },
    "message": "Hi B & C,\nHere's an introduction for the two of you to connect.\nwith love,\nA",
    "introProfile": "{\"name\":\"C\",\"imgSrc\":\"data:image/jpeg;base64,/9j/4AAQS….f/2Q==\"}"
  }
}]
~~~~

#<a name="othernotes"></a>Other Notes

## Duplicate Posts 
In the current UI and SpecialK server design, when a post content is sent to multiple agent connections, it is stored with 
each connection for privacy and this is by design. Each of those post instances then has its own lifetime and could be updated 
independently as far as the server is concerned.  When a client subsequently queries the server (with an evalSubscribeRequest 
feedExpr), the server may return multiple instances of the original post content depending upon query. In order to display as 
a single post , e.g. when user agent A sends a post to B, C, & D, the UI may need to join the resulting post copies into 
one post for presentation.
