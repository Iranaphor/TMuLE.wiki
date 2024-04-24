This page will (i) outline what TMuLE is how it can improve your workflow, (ii) walk you through an example configuration, and (iii) offer guidence on how to improve your experience with TMuLE.

# TMux and TMuLE

Many ROS applications require many terminals to be opened to run specific items, or for all items to run under a single launch file. TMux offers a tidier alternative, where each terminal session is created in the background rather than being physically tied to an physically opened terminal.

This enables many benefits such as being able to:
* organise active ROS nodes into groups and see all their logs independently
* see all terminals when SSH'ing into a remote robot
* collaboratively monitor an active system from multiple computers
* close the terminal window without ending any nodes

TMuLE is a python wrapper which facilities better management of TMuX sessions through the use of a single configuration file. A TMuLE file (aka `.tmule`), works by specifying each script which needs to be run, and with a single command can launch an entire ROS system under TMux.

## Instalation

To install TMux, use the following command:

```bash
sudo apt-get install tmux
```

To install TMuLE, use the following command:

```bash
pip install tmule==1.5.9
```

or alternatively:

```
git clone https://github.com/marc-hanheide/TMuLE.git
cd TMuLE
sudo python setup.py install
```


## TMux Control

While TMux does support limited mouse control (explained below), the primary methods of handling TMux are external commands, internal commands, and keyboard shortcuts. This section, will go over the general control of tmux, for further details after, see the TMux [CheatSheet](https://tmuxcheatsheet.com/).

### External Commands

These types of commands are performed when outside of a TMux session. They include things such as session management and overall control. 

There are three key commands: `tmux list-sessions` is used to list all current sessions, `tmux attach` is used to enter and navigate a session to view active processes, and `tmux kill-session -t <<session_name>>` is used to completely destroy a session selected by name.

You can see a full list of options using the command `man tmux`.


### Internal Commands

These types of commands are performed once inside a TMux session. To enter the session first use the command `tmux attach`. Once you are in the session, you may see the green bar at the bottom of the page. If you hold `Ctrl` and press `b`, then release `Ctrl` and press `:`, you will see the green bar turn yellow. This has opened the command mode. 

You can type any TMux command freely here, using tab-based auto-completion to assist.

The commands in green on the CheatSheet above can be typed here (ommiting the `:` in their entries).

To enable minimal mouse support for selecting which pane within a window to focus on, the command `set mouse on`, can be entered within the command mode window, this can also be entered within the `.tmux.conf` file to be enabled by default.

### Keyboard Shortcuts

Once you become more familiar with TMux, utilising Keyboard shortcuts can be a much faster method of navigating the system. For each shortcut, the combination of `Ctrl+b` is used first to identify a shortcut is being used.

Here are a list of commonly used shortcuts:
* disconnect from tmux: `Ctrl+b, d`
* move to next window: `Ctrl+b, n`
* move to previous window: `Ctrl+b, p`
* open a window selector: `Ctrl+b, w`
* move to a specific pane: `Ctrl+b, ARROWKEY`
* zoom/unzoom a pane to fullscreen: `Ctrl+b, z`

To navigate the history of a pane, edit mode can be used. Once in edit mode, a yellow box will appear in the corner of the pane:
* enter edit mode: `Ctrl+b, [`
* exit edit mode: `q`

Shortcut commands are case-sensitive, if you are having problems ensure CapsLock is disabled.

### Further Customisation

Additional shortcuts can be created, and existing ones modified through the `.tmux.conf` file placed in the `$HOME` directory. 

```sh
# Alt-arrow keys without prefix key to switch panes
bind -n M-Left  select-pane -L
bind -n M-Right select-pane -R
bind -n M-Up    select-pane -U
bind -n M-Down  select-pane -D

# Shift arrow to switch windows
bind -n S-Left  previous-window
bind -n S-Right next-window
```

In the example above, additional bindings have been created to allow, for instance, `Alt+ARROWKEYS` to navigate between panes in a window. Included also, are commands to make `Shift+ARROWKEYS` to move between windows in a session.

# TMuLE Configuration File

TMux organises its running processes under a three-level heirarchy: Sessions, Windows, and Panes. In TMux a pane is capable of running a single process, a window can visually represent multiple panes, and a session contains all windows. If you have used Tilix or Terminator in the past, this could be considered of the same level as a window, with each individual process running considered a pane.

## Structure of `.tmule`

Below is an example of a simple .tmule file:

```yaml
session: wiki_tmule_example_1
init_cmd: |
  #exec /bin/bash

  #Setup configuration
  cd @TMULE_CONFIG_DIR@ || true
  set -o pipefail

  #Export Environment Variables
  export FOO="publishing foo"
  export BAR="publishing bar"

windows:
- name: my_window_1
  panes:
  - 'rostopic pub /foo std_msgs/String "data: $FOO"'
  - rostopic echo /foo

- name: my_window_2
  panes:
  - 'rostopic pub /bar std_msgs/String "data: $BAR"'
  - rostopic echo /bar

```

The `session` is used to identify the name of the entire tmux session, if an active session is running by the same name this may cause conflicts so ensure your session names are kept unique.

The `init_cmd` is the list of commands which are executed for each pane as it is opened, you can consider it as an extension to your `.bashrc` file.

The `windows` section is used to identify each window you wish to create, that being each group of processes. Each window group contains an identiying `name` (which must be unique to the session), along with a list of `panes`, where each pane contains a string of the command to run within the virtual terminal. Note that if the command contains a `:` within it, the entire line must be wrapped in quotes.

There are additional fields also which can be included within a window, these are discussed below.

## Running a `.tmule`

There are four commands which can be applied to the `.tmule` configuration to control the session. These options can be called in the manner as shown in the example below:
```bash
tmule -c $FILE launch
tmule -c $FILE stop
tmule -c $FILE relaunch
tmule -c $FILE terminate
```
To construct the session the `launch` option should be selected, this will execute the file as described above. The `stop` option will perform a `Ctrl+c` three times in each pane of the session. The `relaunch` option will perform the `stop` option first on each pane, then the `launch` option again. The `terminate` option will perform the `stop` option first, then will kill the session, deleting all trace of the virtual terminals. 
 

# Extended TMuLE Functionality

To improve the reliability of deploying a ROS system with the use of TMuLE, there are further functionalities available, these will be discussed here.


## Tags

In order to manage subsystems more effectively, the `tags` system can be utilised. This enables micro-management of systems such as navigation, communication, or sensors from a macro-perspective. The example snippet below shows the set of windows launched with appropriate tags included for each.

```yaml
windows:
- name: my_window_1
  panes:
  - 'rostopic pub /foo std_msgs/String "data: $FOO"'
  - rostopic echo /foo
  tags: ['foo_based_panes', 'topic_window']

- name: my_window_2
  panes:
  - 'rostopic pub /bar std_msgs/String "data: $BAR"'
  - rostopic echo /bar
  tags: ['bar_based_panes', 'topic_window']

```

To utilise these tags, the selected tmule command must be appended with the `-t` option, followed by the name of the tag to select. In the following example only the windows tagged with `bar_based_panes` would be relaunched. 

```bash
tmule -c $CONFIG_FILE relaunch -t bar_based_panes
```

This type of command may be useful if, for instance, there is a problem with the camera on a robot but there is no reason to restart the entire system.


## Checks

To verify the system is launching without issue, the check system can be used. This system allows conditions to be listed for each window so that it will only continue processing the remainder of the `.tmule` if the check condition passes.

In the following example snippet, the second window will not be processed until the `rostopic list` command contains the topic named `foo` which is established within the panes of the first window.

```yaml
windows:
- name: my_window_1
  panes:
  - 'rostopic pub /foo std_msgs/String "data: $FOO"'
  - rostopic echo /foo
  check: 'rostopic list | grep foo'

- name: my_window_2
  panes:
  - 'rostopic pub /bar std_msgs/String "data: $BAR"'
  - rostopic echo /bar

```

Ths check condition attempts to complete 20 times, if it has not passed after that, the execution of the `.tmule` is aborted. To extend the time for slow launching nodes to spin up, a sleep can be included with the check condition as with the below example.

```yaml
  check: 'sleep 10; rostopic list | grep foo'
```

If you with to inspect the system while it is launching, you can open a new terminal and connect to the session to inspect. If you have systems which you would like to stall for manual input, you can utilise a check condition such as the following example. In which the check condition will wait till the `/foo` topic recieves a message. This will prevent the cycling of the check condition and allow for manual inspection of problems without a time limit.

```yaml
  check: 'rostopic echo /foo -n 1'
```


## Window Selection

The `-w` command can be used in order to spoecify a specific window to launch, the example command below will only launch the window specified.

```bash
tmule -c $CONFIG_FILE launch -w my_window_2
```

This may be useful if you with to stop a specific window from executing, or relaunch a specific window causing issues but not an entire sub-system. 


## Launch Delays

The `-W` command can be used for including further delay into the launching of the system, in the example below, after each command is run, the system will wait 3 seconds before starting the next pane.

```bash
tmule -c $CONFIG_FILE launch -W 3
```

Note: if dependent nodes require extra time to spin up, use of the check condition is highly advised.
