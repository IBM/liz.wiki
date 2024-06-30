# Manual FVT Testing

This test plan concerns manual tests for the Installation Assistant for Linux on IBM Z app. The app is available at the following location.

https://pages.github.ibm.com/linuxonz/liz/#/

Tests should be carried out using one of the following browsers.

* Google Chrome (latest)
* Firefox (latest)
* Apple Safari (latest)
* Microsoft Edge (latest)

Ideally if executing the various test buckets they will be executed on different operating systems to increase the overall coverage.

## Test Bucket: Cards

This test buckets concerns working with the cards as found on the initial landing page of the app.

1. On the landing page make sure you see three cards named `Review system requirements`, `Modify an existing Linux on IBM Z parameter file`, `Review next installation steps`. Note that the `Modify an existing Linux on IBM Z parameter file` card is called `Compose a new Linux on IBM Z parameter file` if there is no pre-existing parameter file.
2. On the landing page make sure the `Modify an existing Linux on IBM Z parameter file` card has a status indicator at its right side. You will be required to monitor the status of this icon during your tests. The status icon may indicate if invalid data has been provided.
3. Try to expand each card using the expand icon in the upper right corner of each card. Note that if no parameter file has been composed yet the `Compose a new Linux on IBM Z parameter file` card can't be expanded.
4. Make sure that while a card is in expanded state that its name becomes part of the URL. The URL will contain an anchor if a card is expanded. Additionally the name of a card becomes part of the breadcrumb trail.
5. Also make sure that each card can be collapsed using its expand/collapse icon AND the `Close` button if any.
6. Make sure the information on each card is readable and can be interacted with. For instance some cards contain an expandable section.

### Test Bucket: Cards (after having created a parameter file)

1. Expand the `Modify an existing Linux on IBM Z parameter file` card.
2. Make sure it contains information about which Linux distribution has been selected to create the parameter file for.
3. Make sure the generated parameter file contents is shown.
4. Make sure the generated parameter file contents can be copied to the clipboard.
5. Collapse the `Modify an existing Linux on IBM Z parameter file` card.

### Test Bucket: Cards (Next steps)

1. Expand the `Review next installation steps` card.
2. Make sure it contains information according to the data you provided while composing the parameter file.
3. Verify that a section for both VNC and SSH support is available if you did configure it accordingly.
4. Make sure the IP address and password information can be copied to the clipboard.

## Test Bucket Edit Flow: RHEL

Note: Make sure there is no prior parameter file. You can verify the existence of a parameter file on the landing page. On the `Compose a new Linux on IBM Z parameter file` card the button to download an already existing parameter file should be unavailable.

1. Start the parameter file creation flow from the `Compose a new Linux on IBM Z parameter file` card by clicking the `Compose parameter file` button.
2. On the `Select Linux distribution` step choose `RHEL` step select a distribution w/ a corresponding version. Currently there's only one version available for `RHEL`.
3. Make sure the `Next` button on the button bar turns blue after having chosen a Linux distribution and version.
4. On the `Review system requirements` step review the available information. Make sure it sounds constant and reasonable.
5. Press `Next`.
6. On the `Specify network device` step choose `OSA` as a device type.
7. Provide a Read, Write and Data channel ID.
8. Make sure the `Next` button turns blue once correct data has been provided.
9. On the `Specify network address` step provide data for the `Host IP address`, `Gateway IP address` and the `Nameserver IP address`.
10. Make sure the `Next` button turns blue once correct data has been provided.
11. On the `Designate installation source` step provide an URL to the installation media.
12. Leave the remainder of the page as is.
13. Make sure the `Next` button turns blue once correct data has been provided.
14. On the `Review parameter file` step make sure a parameter file has been generated. Make sure the file is consistent and reasonable.
15. Try to copy the contents of the textarea field to the clipboard.
16. Verify to download the generated parameter file using the download icon on the textarea field.
17. Proceed to the next step using the blue `Next` button.
19. On the `Summary` step leave the provided settings unmodified.
20. Press the blue `Finish` button.
21. After returning to the landing page, make sure the `Modify an existing Linux on IBM Z parameter file` card now has a `Download parameter file` button.

## Test Bucket Edit Flow: RHEL (VLAN)

Note: This verification flow requires an existing parameter file that has been created as explained earlier.

1. Start the parameter file creation flow from the `Modify an existing Linux on IBM Z parameter file` card by clicking the `Edit parameter file` button.
2. Make sure the flow starts with a `Existing settings found` step.
3. Move on by pressing the blue `Next` button.
4. Leave the data on the `Select the Linux distribution` step unmodified.
5. On the `Specify network device` step toggle VLAN support and provide a reasonable VLAN ID.
6. Proceed to the `Review parameter file` step.
7. Make sure reasonable VLAN specific data has been added to the generated parameter file.
8. Proceed to the `Summary` step and press the blue `Finish` button.
9. On the `Modify an existing Linux on IBM Z parameter file` card make sure the card title is accompanied by a blue checkmark icon.

## Test Bucket Edit Flow: RHEL (multi port card support)

Note: This verification flow requires an existing parameter file that has been created as explained earlier.

1. Start the parameter file creation flow from the `Modify an existing Linux on IBM Z parameter file` card by clicking the `Edit parameter file` button.
2. Make sure the flow starts with a `Existing settings found` step.
3. Move on by pressing the blue `Next` button.
4. Leave the data on the `Select the Linux distribution` step unmodified.
5. On the `Specify network device` step toggle `Use multiple port per CHIPID` support and use Port 1 on the subsequent radio button group.
6. Proceed to the `Review parameter file` step.
7. Make sure reasonable port specific data has been added to the generated parameter file.
8. Also make sure the port specific data correlates with Port 1 as selected earlier on.
9. Proceed to the `Summary` step and press the blue `Finish` button.
10. On the `Modify an existing Linux on IBM Z parameter file` card make sure the card title is accompanied by a blue checkmark icon.

## Test Bucket Edit Flow: RHEL (Netmask, IP prefix support)

Note: This verification flow requires an existing parameter file that has been created as explained earlier.

1. Start the parameter file creation flow from the `Modify an existing Linux on IBM Z parameter file` card by clicking the `Edit parameter file` button.
2. Make sure the flow starts with a `Existing settings found` step.
3. Move on by pressing the blue `Next` button.
4. Leave the data on the `Select the Linux distribution` step unmodified.
5. On the `Specify network address` step provide either a custom netmask and/or IP prefix.
6. Make sure that if you provided a custom netmask a corresponding IP prefix or vice versa gets computed.
7. Proceed to the `Review parameter file` step.
8. Make sure reasonable netmask and IP prefix specific data has been added to the generated parameter file.
9. Proceed to the `Summary` step and press the blue `Finish` button.
10. On the `Modify an existing Linux on IBM Z parameter file` card make sure the card title is accompanied by a blue checkmark icon.

## Test Bucket Edit Flow: RHEL (custom username and password)

Note: This verification flow requires an existing parameter file that has been created as explained earlier.

1. Start the parameter file creation flow from the `Modify an existing Linux on IBM Z parameter file` card by clicking the `Edit parameter file` button.
2. Make sure the flow starts with a `Existing settings found` step.
3. Move on by pressing the blue `Next` button.
4. Leave the data on the `Select the Linux distribution` step unmodified.
5. On the `Designate installation source` step provide a custom username and password.
6. Make sure that the computed URL field will contain both the now additionally provided username and password.
7. Proceed to the `Review parameter file` step.
8. Make sure reasonable installation data has been added to the generated parameter file that contains the now added username and password.
9. Proceed to the `Summary` step and press the blue `Finish` button.
10. On the `Modify an existing Linux on IBM Z parameter file` card make sure the card title is accompanied by a blue checkmark icon.

## Test Bucket Edit Flow: RHEL (parameter file tailoring)

Note: This verification flow requires an existing parameter file that has been created as explained earlier.

1. Start the parameter file creation flow from the `Modify an existing Linux on IBM Z parameter file` card by clicking the `Edit parameter file` button.
2. Make sure the flow starts with a `Existing settings found` step.
3. Move on by pressing the blue `Next` button.
4. Leave the data on the `Select the Linux distribution` step unmodified.
5. Proceed straight to the `Review parameter file` step.
8. Make sure reasonable data has been generated.
7. Add a custom new line to the generated parameter file by adding a key/value pair to it.
8. Make sure that you get a notification that calls out the the parameter file data has been manually modified.
9. Move one step back using the grey `Back` button.
10. Make sure that any proceeding step is now in read only mode and additionally has an info banner that calls out that the manual modification needs to be preset prior to being able to again edit its data.
11. Proceed to the `Summary` step and press the blue `Finish` button.
12. On the `Modify an existing Linux on IBM Z parameter file` card make sure the card title is accompanied by a blue checkmark icon.

## Test Bucket Edit Flow: RHEL (RoCE)

Note: This verification flow requires an existing parameter file that has been created as explained earlier.

1. Start the parameter file creation flow from the `Modify an existing Linux on IBM Z parameter file` card by clicking the `Edit parameter file` button.
2. Make sure the flow starts with a `Existing settings found` step.
3. Move on by pressing the blue `Next` button.
4. Leave the data on the `Select the Linux distribution` step unmodified.
5. On the `Specify network device` step choose `RoCE` instead of `OSA` as a device type.
6. Provide the appropriate mandatory data.
7. Proceed to the `Review parameter file` step.
8. Make sure reasonable data has been added to the generated parameter file that contains the now added `RoCE` device type support.
9. Proceed to the `Summary` step and press the blue `Finish` button.
10. On the `Modify an existing Linux on IBM Z parameter file` card make sure the card title is accompanied by a blue checkmark icon.

## Test Bucket Edit Flow: RHEL (IPv6)

Note: This verification flow requires an existing parameter file that has been created as explained earlier.

1. Start the parameter file creation flow from the `Modify an existing Linux on IBM Z parameter file` card by clicking the `Edit parameter file` button.
2. Make sure the flow starts with a `Existing settings found` step.
3. Move on by pressing the blue `Next` button.
4. Leave the data on the `Select the Linux distribution` step unmodified.
5. On the `Specify network address` step choose `IPv6` instead of `IPv4` as a internet protocol version.
6. Provide the appropriate mandatory data.
7. Proceed to the `Review parameter file` step.
8. Make sure reasonable data has been added to the generated parameter file that contains the now added `IPv6` internet protocol support.
9. Proceed to the `Summary` step and press the blue `Finish` button.
10. On the `Modify an existing Linux on IBM Z parameter file` card make sure the card title is accompanied by a blue checkmark icon.

## Test Bucket Edit Flow: RHEL (freeform testing)

Note: This verification flow requires an existing parameter file that has been created as explained earlier.

1. Start the parameter file creation flow from the `Modify an existing Linux on IBM Z parameter file` card by clicking the `Edit parameter file` button.
2. Make sure the flow starts with a `Existing settings found` step.
3. Move on by pressing the blue `Next` button.
4. Leave the data on the `Select the Linux distribution` step unmodified.
5. Modify data on any subsequent step.
6. Try to provide unreasonable as well as reasonable data to see how the application behaves.
7. Note down unreasonable responses or behaviour of the application.
8. Invalid data should be called out by the application as such and you should be informed that the generated data may be unusable.

## Test Bucket Edit Flow: RHEL (context help)

Note: This verification flow requires an existing parameter file that has been created as explained earlier.

1. Start the parameter file creation flow from the `Modify an existing Linux on IBM Z parameter file` card by clicking the `Edit parameter file` button.
2. Make sure the flow starts with a `Existing settings found` step.
3. Also make sure that the context help panel is present. It can be toggled using the question mark icon at the upper right of the application menu bar.
4. Move on by pressing the blue `Next` button.
5. Leave the data on the `Select the Linux distribution` step unmodified.
6. Proceed through any subsequent step and make sure the context help text corresponds with the current step.

## Test Bucket Edit Flow: SLES and Ubuntu

Note: Support for both SLES and Ubuntu is currently experimental.

1. Try to test as much of the capabilities available.
2. On the `Select the Linux distribution` step make sure a notification is shown that calls out that both SLES and Ubuntu is deemed as experimental.
3. Try to verify that the parameter file format generated varies depending on which Linux distribution was chosen.

## Test Bucket Auxiliary: Reset

1. On the landing page of the application expand the about menu using the Linux penguin icon on the upper right of the application.
2. On the about menu reset the current application setting by pressing the `Prune settings` menu item.
3. Make sure a modal confirms the deletion of the application settings.
4. The application should now return to its factory default state.

## Test Bucket Auxiliary: Build date and Commit Hash

1. On the landing page of the application expand the about menu using the Linux penguin icon on the upper right of the application.
2. On the about menu verify that data for both the build date and the commit hash is available.
3. Try to make sure that both the build date and commit hash can be copied to the clipboard.

## Test Bucket Auxiliary: Theme support

1. On the landing page of the application expand the about menu using the Linux penguin icon on the upper right of the application.
2. On the about menu try to toggle dark theme support using the `Theme` toggle.
3. Verify that the application switches to dark mode.

## Test Bucket Auxiliary: Operating system theme support

1. On the landing page of the application expand the about menu using the Linux penguin icon on the upper right of the application.
2. On the about menu try to toggle dark theme support using the `Use operating system theme support` toggle.
3. Verify that the application switches to the them that is used by the operating system.
4. Verify that the `Theme` toggle now is rendered in read only mode.

## Test Bucket Auxiliary: Keyboard navigation support

1. On the landing page of the application expand the about menu using the Linux penguin icon on the upper right of the application.
2. Make sure you can tab into the about menu using the `Tab` key.
3. Make sure you can tab thought the various items on the about menu using the `Tab` key.
4. Make sure you can navigate back and forth between the various items using either the `Up` or `Down` arrows keys.
5. Make sure you can trigger an item on the about menu by pressing the `Enter` key.
6. Make sure the about menu closes once focused using the `Escape` key.

# Automated FVT Testing

Jest can be used to automate the aforementioned test cases especially if used together with [WebdriverIO](https://github.com/webdriverio/webdriverio) or similar.