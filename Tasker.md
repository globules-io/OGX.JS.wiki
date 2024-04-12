> Starting at version 1.38, OGX.JS supports background tasks. OGX.Tasker is built as a static class.

### Methods

     OGX.Tasker.add(_ID_, _FUNCTION_, _PARAMS_, _RECURRING_, _BLUR_ONLY_);
     OGX.Tasker.remove(_ID_); 

#### Run a background task once

    OGX.Tasker.add('test', () => {console.log('I ran!');});

#### Run a background task once with parameters

    OGX.Tasker.add('test', (msg) => {console.log(msg);}, 'I ran');

#### Run a recurring background task with parameters every 2 minutes

    OGX.Tasker.add('test', (msg) => {console.log(msg);}, 'I ran', 2 * 60 * 1000);

#### Run a recurring background task with parameters every 2 minutes when the tab is blured

    OGX.Tasker.add('test', (msg) => {console.log(msg);}, 'I ran', 2 * 60 * 1000, true);

#### Remove a task

    OGX.Tasker.remove('test');