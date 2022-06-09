# Deployment - Configuration of Gorilla

> Note 1: This guide applies only to games using the [Neurocog.js](https://github.com/Brain-Development-and-Disorders-Lab/Neurocog.js) library.

> Note 2: In this section of the guide, you work primarily with the game, not the server.

## Neurocog.js configuration

Prior to compiling or collating resources for the game, ensure that the Neurocog.js configuration file has been setup correctly.

### Resources

The configuration file contains a `resources` field that should either:

Be empty:

```JavaScript
{
  // ...
  resources: {},
  // ...
}
```

Or, contain a collection of key-value pairs relating a key for the resource to the relative resource path when running the neurocognitive task on your computer:

```JavaScript
{
  // ...
  resources: {
    'a': '/resources/a.json',
    'b': '/resources/b.json',
  },
  // ...
}
```

### Stimuli

The configuration file contains a `stimuli` field that should either:

Be empty:

```JavaScript
{
  // ...
  stimuli: {},
  // ...
}
```

Or, contain a collection of key-value pairs relating a key for a stimulus to the relative stimulus path when running the neurocognitive task on your computer:

```JavaScript
{
  // ...
  stimuli: {
    'a': '/stimuli/a.jpg',
    'b': '/stimuli/b.png',
  },
  // ...
}
```

### Manipulations

Manipulations are effectively experimental variables such as trial length, number of trials, or attributes relating to the displayed stimuli. These can take a variety of formats, but ultimately they must be a format that can easily be serialized into a basic string when integrating with Gorilla. Typically these formats are `boolean`, `number`, and `string`.

If any manipulations have been configured in the task, they should be stored in structure similar to how `resources` are setup. The configuration file contains a `manipulations` field that should either:

Be empty:

```JavaScript
{
  // ...
  manipulations: {},
  // ...
}
```

Or, contain a collection of key-value pairs relating a key for the manipulation to the manipulation value:

```JavaScript
{
  // ...
  manipulations: {
    'variableA': 123,
    'variableB': true,
  },
  // ...
}
```

## Building an existing game

To prepare for deployment to Gorilla, first follow the instructions in the game README.md file. If you are deploying games managed by the Brain Development and Disorders Laboratory, you will need to install the Yarn package manager. Then, run the command `yarn` in the root directory of the game to install all dependencies for the game.

After ensuring all dependencies are installed, run the following command to build the game:

```Shell
$ yarn build
```

OR, for games that include a server component:

```Shell
$ yarn build:game 
```

If successful, this will generate build output files in a `dist/` directory.

## Gorilla configuration

To finalize integration with Gorilla, ensure that _Use Head_, _Use Manipulations_, and _Use Metrics_ are selected under the _Toolbox_ tab in the Gorilla task.

Working from the directory containing all game resources (`dist/` or similar), a number of files may need to be uploaded to Gorilla.

### Resources

Upload the `index.js` or all other JavaScript files to the _Resources_ tab in the Gorilla task. For each JavaScript file, add the following line under the _Head_ tab in the Gorilla task, substituting the filename for `[name]`:

```HTML
<script src="{{ resource '[name].js' }}" defer></script>
```

This is to tell Gorilla that you have uploaded a custom JavaScript resource that should be loaded before running the experiment (the `defer` keyword is critical for this to work).

### Stimuli

Upload all stimuli specified in the `stimuli` attribute of the configuration file to the _Stimuli_ tab in the Gorilla task.

### Manipulations

Under the _Manipulations_ tab in the Gorilla task, create a new manipulation for each of the manipulations defined by the `manipulations` attribute in the configuration file. The key on the Gorilla platform should match the key in the configuration file. Set a default value that matches the format of the manipulation.

### Metrics

The keys listed in _Metrics_ should align exactly with the data points being recorded by jsPsych. This can only be done manually, by checking any references to the `jsPsych.data` object in your source code, and checking what data points or variables the task is recording.

