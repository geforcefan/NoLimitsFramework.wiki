### Quick example how to use and trigger sounds

        import com.nolimitsframework.sound.*;
        import com.nolimitsframework.trigger.*;
        ...
        Sound halloSound = new Sound("Hallo.ogg");
        TriggerManager.addTrigger("Coaster, playHallo", halloSound, "play");

### Attaching to a scenery object
 
        import com.nolimitsframework.constraints.*;
        ...
        halloSound.attachConstraint(new AttachTo(new SceneryObject("Cube")));