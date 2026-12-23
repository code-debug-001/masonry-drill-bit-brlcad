==========BRL-CAD TUTORIAL==========

> in ubuntu command line type 'cd projects-brlcad' to move to main directory. 
now type 'mkdir new-project' to make the folder called "new-project"
now type 'cd new-project' to move to project directory. 
now type 'mged part.g'
you have now created and opened a brlcad file.

> first line in mged command should be 'units mm'

> in body.s rcc 0 0 0  0 0 26  1.5

this line creates a new 3d mesh called body.s 
rcc means it creates a cylinder
0 0 0 is the center point of cylinder at bottom and 0 0 26 is center point of cylinder at top
1.5 is the radius of the cylinder

> draw pipe.s

very important command to basically display a part that already exists but is not rendered

> sed pipe.s
keypoint 0 0 0
rot 0 0 180
accept

this sends the 3d mesh called pipe.s into solid edit mode (sed)
'keypoint 0 0 0' means the modification will be along that point
'rot 0 0 180' means rotate 180 degree along z axis
now the object will be in dotted lines mode. finally click accept to make it object

> r drill_body.r u body.s - twist_pipe.s - twist_pipe_copy.s

boolean operation to create a region called drill_body.r by subtracting twist_pipe.s & twist_pipe_copy.s from body.s

> **the tcl programming language takes a space as a major break. this is very important in debugging

> ** use [] to return a value from whatever happens inside the [] . Eg, set a [expr {2 +3}]

> ** use {} for running a syntax or a code . Eg, for {set i 0} {$i < 3} {incr I} {.../the code/....}   , OR , expr {2 + 3}   , OR , if {../condition/..} {../code/..} else {../code/..}

> ** use () for mathematical functions , Eg, cos(4)

> set pitch 0.50

creates a variable called 'pitch' with the value 0.50
when further coding, if the value 0.50 inside the 'pitch' needs to be accessed, type '$pitch' instead of 'pitch'

> kill cone.s

this commands deletes a body called cone.s

> draw *

shows every single object in the drawing view

> Z

clears all objects from the drawing view

> r body.r u top.s u bottom.s

boolean operation to create a region called body.r by combining top.s & bottom.s 

> ** File > Preferences > Special Characters > Tcl Evaluation
This is very important otherwise, Tcl code will not run in brlcad mged

> ** important degugging tip is to type 'ls' in mged and see existing objects. kill all those objects for error free designing. this can happen when you run a predefined shape like coil in the fresh file

> ** typing 'ls' to check the list is also important because sometimes, the created body can have a different name from what you would expect

> copy twist_pipe.s twist_pipe_copy.s

creates a copy of 'twist_pipe.s' called 'twist_pipe_copy.s'

>** all rendering operations happens inside the linux terminal and not inside the mged terminal

> a region (.r) cannot be rotated. only a solid (.s) can be rotated

=========CODE==========

units mm

coil -d 19.05 -w 9.5 -p 32.7 -n 8 flute_coil	
/*there is a glitch where the default coil by name 'coil/' & 'coil_core.s' is created at first. hit 'ls' and find the coils and delete. then use up arrow to draw the coil again*/

draw flute_coil_core.s
copy flute_coil_core.s flute_coil_core_a.s
draw flute_coil_core_a.s
sed flute_coil_core_a.s
keypoint 0 0 0
rot 0 0 180
accept

in flute_body.s rcc 0 0 -50 0 0 320 9

r masonry_drill_bit_body.r u flute_body.s - flute_coil_core.s - flute_coil_core_a.s

Z

draw masonry_drill_bit_body.r

in tip_base_tube.s rcc 0 0 270 0 0 5 12

in tip_top_cone.s trc 0 0 275 0 0 5 12 2

in tip_cut.s rpp 1 20 1 20 270 290

copy tip_cut.s tip_cut_a.s
draw tip_cut_a.s
sed tip_cut_a.s
keypoint 0 0 0
rot 0 0 90
accept

copy tip_cut_a.s tip_cut_b.s
draw tip_cut_b.s
sed tip_cut_b.s
keypoint 0 0 0
rot 0 0 90
accept

copy tip_cut_b.s tip_cut_c.s
draw tip_cut_c.s
sed tip_cut_c.s
keypoint 0 0 0
rot 0 0 90
accept

r tip_uncut.r u tip_base_tube.s u tip_top_cone.s

r masonry_drill_bit_tip.r u tip_uncut.r - tip_cut.s - tip_cut_a.s - tip_cut_b.s - tip_cut_c.s

Z

draw masonry_drill_bit_body.r
draw masonry_drill_bit_tip.r

in tip_fix_tube.s rcc 0 0 270 0 0 2.5 9

in tip_fix_cone.s trc 0 0 272.5 0 0 2.5 9 2

r masonry_drill_bit_tip_fix.r u tip_fix_tube.s u tip_fix_cone.s

Z

draw masonry_drill_bit_body.r
draw masonry_drill_bit_tip.r
draw masonry_drill_bit_tip_fix.r

in shank_cone.s trc 0 0 -50 0 0 -5 9 4

in shank_body.s rcc 0 0 -55 0 0 -50 4

in shank_cut_tube.s rcc 2 2 -70 0 0 -20 2

in shank_cut_top_cone.s trc 2 2 -70 0 0 5 2 1

in shank_cut_bottom_cone.s trc 2 2 -90 0 0 -5 2 1

copy shank_cut_tube.s shank_cut_tube_a.s
draw shank_cut_tube_a.s
sed shank_cut_tube_a.s
keypoint 0 0 0
rot 0 0 180
accept

copy shank_cut_top_cone.s shank_cut_top_cone_a.s
draw shank_cut_top_cone_a.s
sed shank_cut_top_cone_a.s
keypoint 0 0 0
rot 0 0 180
accept

copy shank_cut_bottom_cone.s shank_cut_bottom_cone_a.s
draw shank_cut_bottom_cone_a.s
sed shank_cut_bottom_cone_a.s
keypoint 0 0 0
rot 0 0 180
accept

r shank_cut.r u shank_cut_tube.s u shank_cut_top_cone.s u shank_cut_bottom_cone.s u shank_cut_tube_a.s u shank_cut_top_cone_a.s u shank_cut_bottom_cone_a.s

r masonry_drill_bit_shank.r u shank_body.s - shank_cut.r

Z

draw masonry_drill_bit_body.r
draw masonry_drill_bit_tip.r
draw masonry_drill_bit_tip_fix.r
draw shank_cone.s
draw masonry_drill_bit_shank.r




