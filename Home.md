Welcome to the EnigmaticEcho wiki!

## modules
- Call DALLE
  - call api with prompt and receive image
- post SNS
  - twitter(x)
  - bluesky
  - mixi2?

## Basic Flow
```mermaid
sequenceDiagram
    participant sc as Sctipt(GithubActions)
    participant dl as DALLE
    participant sns as sns
    
    sc ->> dl: call image generation request
    dl -->> sc: return image
    sc ->> sns: post image
    sns -->> sc: 
```