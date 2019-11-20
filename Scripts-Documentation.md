Scene switch panel
   * REQUIRES EVENTSYSTEM (an object) TO WORK
   * RightControllerScriptAlias needs UI pointer to interact with canvas

LeftControllerScriptAlias
   * Attached scripts
       * Controller_Menu_Popup
          * Vision: CenterEyeAnchor object of Oculus
          * Tracks the center of the headset
          * Where the vision changes are: Depth of field, Colorblind
      * Scene Panel: SceneSwitchPanel object
          * Popup panel for switching to different scenes
Children
* InstructionsL
   * A series of canvases, each is a label of the button
* OculusTouchForQuestAndRiftS_Left
   * Controller model for the left hand
* RightControllerScriptAlias
   * Attached scripts
* VRTK_Pointer
   * Allows teleport with trigger on right hand
* VRTK_UI Pointer
   * Allows interaction with UI panels (scene switch panel)
* VRTK_Straight Pointer Renderer
   * Shows the laser when pointing at things
* Right Controls
   * Panel: Teach Control object
   * Instruction panel in front of face in each scene (welcome to…)
   * Controls L: InstructionsL object
* Words attached to the left controller
   * Controls R: InstructionsR object
* Words attached to right controller
   * Children
   * InstructionsR
* A series of canvases, each is a label of the button
* OculusTouchForQuest And RiftS_Right
* Controller model for the right hand
