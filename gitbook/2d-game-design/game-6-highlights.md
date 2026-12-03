# Game 5: Platformer Highlights

## Due to time, we will cover the following:

* Platformer Movement (Video 1)
* Importing Sprite Sheets (Video 1)
* Enemy Movement & Paths (Video 2)
* Tile Sets (class and video 3)
* Big Room with a follow view (class and video 3)

{% embed url="https://youtu.be/wkFGUwKOyyk" %}

{% embed url="https://youtu.be/AKFEUd2yoy4" %}

{% embed url="https://youtu.be/1tCUKsMl_Bs" %}

## Platformer Movement Script

```

/* 
INSTRUCTIONS: 
Run This Function in END STEP event

In addition, you need to have a few variables in the create event
of your object:
    jumpSpeed = 0
    canJump = true
    playerSpeed = 5
    jumping = false
    maxFall = 15
    grav = 1
*/


/*********************/
/*Horizontal Movement*/
/*********************/

var move = -keyboard_check(vk_left) + keyboard_check(vk_right);

// Moving right
if (move == 1) {
    // place_free checks ONLY against solid objects, ignoring non-solids
    if (place_free(x + playerSpeed, y)) {
        x += playerSpeed;
    } else {  
        move_contact_solid(0, playerSpeed);
    }
}
// Moving left
else if (move == -1) {
    if (place_free(x - playerSpeed, y)) {
        x -= playerSpeed;
    } else {
        move_contact_solid(180, playerSpeed);
    }
}


/*******************/
/*Vertical Movement*/
/*******************/

jumping = false;

// Check if there is NO solid ground 1 pixel below, or if moving upward
if (place_free(x, y + 1) or jumpSpeed > 0) {
    jumping = true;
}

if (jumping) {
    // Move up or down if no SOLID object is in the way
    if (place_free(x, y - jumpSpeed)) {
        y -= jumpSpeed;
    }
    // Hit a SOLID object below you
    else if (jumpSpeed < 0) {
        move_contact_solid(270, abs(jumpSpeed));
        jumpSpeed = 0;
    }
    // Hit a SOLID object above you
    else if (jumpSpeed > 0) {
        move_contact_solid(90, abs(jumpSpeed));
        jumpSpeed = -0.1;
    }
    
    jumpSpeed -= grav;
    if (jumpSpeed < -maxFall) {
        jumpSpeed = -maxFall;
    }
}

// If NOT free 1 pixel below (meaning you are on SOLID ground), allow jumping
if (!place_free(x, y + 1)) {
    canJump = true;
}
```

## Animation Control

```
var dir = -keyboard_check(vk_left) + keyboard_check(vk_right)

//put your sprite names here:
var jump_right = sMario_jumpR
var walk_right = sMario_right
var jump_left = sMario_jumpL
var walk_left = sMario_left

image_speed = 3
if (dir == 1){
	if (jumping){
		sprite_index = jump_right;
	}
	else {
		sprite_index = walk_right;
	}
}
else if (dir == -1){
	if (jumping){
		sprite_index = jump_left;
	}
	else {
		sprite_index = walk_left;
	}
}
else {
	if (!jumping and sprite_index = jump_right){
		sprite_index = walk_right;
	} else if (!jumping and sprite_index = jump_left){
		sprite_index = walk_left;
	} else if (jumping and sprite_index = walk_right) {
		sprite_index = jump_right;
	} else if (jumping and sprite_index = walk_left) {
		sprite_index = jump_left;
	}
	image_speed = 0;
	image_index = 0;
}
	
```

## Enemy Move

```
var collision = instance_place(x+hspeed, y+vspeed, all);
var collisionBelowRight = instance_place(x+hspeed+sprite_width, y+1, all)
var collisionBelowLeft = instance_place(x+hspeed-sprite_width, y+1, all)

if (hspeed > 0){
	if (place_empty(x+hspeed+sprite_width, y+1) or
	   (collision >-0 and object_get_solid(collision.object_index)) or
	   (!place_empty(x+hspeed+sprite_width, y+1) and collisionBelowRight > 0 and object_get_solid(collisionBelowRight.object_index) == false )){
		hspeed = -hspeed;
	}
}
else if (hspeed < 0){
	if (place_empty(x+hspeed-sprite_width, y+1) or 
	   (collision >-0 and object_get_solid(collision.object_index)) or
	   (!place_empty(x+hspeed-sprite_width, y+1) and collisionBelowLeft > 0 and object_get_solid(collisionBelowLeft.object_index) == false )){
		hspeed = -hspeed;
	}
}
```

## Jump Attack

```
if (y < other.y and jumpSpeed <= 0){
	instance_destroy(other)
} 
else {
	instance_destroy(self)	
}
```

## Resources

[Mario Sprite Sheet](https://drive.google.com/file/d/1kAJ_KxtlbHOLhRBc9T9NuvlZ2CHGHFph/view?usp=sharing)

[Enemy Sprite Sheet](https://drive.google.com/file/d/1fYdrCbiCGiLoGx3Jj7eykiLtc557QEN0/view?usp=sharing)\
\
[Flying Enemy Sprite Sheet](https://drive.google.com/file/d/1vf-sg-SjtsNS-uD01HT89m43nA7L7VUW/view?usp=sharing)

[Mario Tileset](https://drive.google.com/file/d/1tEzBMb0P0xj7Osa2XejKGwMOyRnnB9N6/view?usp=sharing)
