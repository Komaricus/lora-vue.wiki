In lora-vue you can simply run your topology with Ryu controller and Mininet emulator. Then you open application first time, the default topology will be already running. There arre only two states or network statuses:

1. Emulation is running
2. Emulation is stopped

When network emulation is running, you can monitor your topology and analyze it. But to change topology, you need firstly stop it`s emulation. You can do it by pressing Stop button on top-left of application window.

Now, when network emulation is stopped, you can change your topology. There are a bunch of things that you can do.

## Adding new host

You can add new host to topology by pressing "Add Host" button on top-left of application window. When you clicked  it, host creation mode will activated. You need to click anywhere on topology to add new host. Do not forget to connect host to switch, or it will not included to network emulation next time.

## Adding new switch

You can also add new switch to topology by pressing "Add Switch" button. It works the same as with host creation. Pay your attention that new added switches or hosts not connected with network.

## Adding new link

You can connect your devices by adding new link between them. It`s pretty simple, just press "Add Link" button to activate link adding mode, then click on first device you would like to connect and drag the link to another device. Your devices now connected and available for each other 😀.

## Delete component

Moreover, you can delete any component you want. Delete button is in left side-menu with component info in Settings tab. Note: by deleting host or device you will also delete links, through which it is connected with other components.

## Local saving

Then network is stopped Ryu controller does not watch topology changes, but don`t worry about it! Yout changes will be saved locally in browser.