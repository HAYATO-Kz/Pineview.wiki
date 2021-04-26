# Front-end

### Requirement
- OS: macOS
- Application: Xcode application with iOS Simulator

### Setup

Install Node, Watchman and Cocoapods

```
$ brew install node
$ brew install watchman
$ sudo gem install cocoapods
```

### Installation

After clone the repository and go inside the directory, run following commands in your terminal
```
$ yarn
$ cd ios/ && pod install
```

### Running

There 2 ways to run the Pineview application
 - build with `npx react-native run-ios` command in terminal
 - open the `demo.xcworkspace` file in Xcode and click build button

# Back-end

### Description

This repository is the main backend repository for our application Pineview. Written in Javascript connected to MongoDB library, [mongoose](https://mongoosejs.com/) for pulling data from the database we hosted on [MongoDB Atlas](https://www.mongodb.com/cloud/atlas2). 

### Prerequisites

- Node.js version 13 or above

### Installation

1. Open the Terminal and type the following command: 

```
$ git clone https://github.com/poom201211/BackendFinalProject.git
```

2. Go to the directory (Ask the developer for the ***.env*** file, then drag and drop it into the root of where you have cloned the repository).

```
$ cd BackendFinalProject
```

3. Install the dependencies

```
$ npm install

// For yarn:

$ yarn
```

4. Run the backend

```
$ npm run start

// For yarn:

$ yarn start
```