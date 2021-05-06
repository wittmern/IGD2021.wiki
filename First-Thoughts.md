Game Manager:
--start NoteSystem
--track scores


Note System:
--AudioSource
--array(timestamps, key, ...)
--time between spawn and hit
--current array position
--OnUpdate: if(audiosource.time >= array(current_pos) - time_until_hit:
		Instantiate(Note) (vaguely)
		current_pos ++

Note: 
--kinematic Rigidbody, circle collider
--direction, ... 
--position
--Update: update Position, if(Input right key) and if(can_be_pressed): score, animation, gameObject.deactivate

Hit Manager:
--checks for Key Input


--UI Canvas for the Notes
--Some endpoint collider Object where key can be pressed


Player:
--Add script with dancing methods
