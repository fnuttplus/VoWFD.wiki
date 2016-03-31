Snakes may look long and slithering, but in reality, they actually only consist of a single point on a euclidean plane. The slithering tail is merely a shadow of the snake's past positions in space.

#Moving snakes
Historically, snakes are known for moving forward completely on their own. They are uncontrollable beasts and all you can hope to do is steer them to the left or right. In this game, snakes turn with an arc.
The direction the snake is moving is stored in radians and if you steer it left, a few radians is added to this value, and vice versa if you steer right.
All snake movement and turning is dependent on the time that has elapsed since the snake moved last so that it is constant even if frame rate is inconsistent.

#Drawing snakes
After a snake has moved, a square is drawn around it's head. Pixels that are part of previous location is skipped.

    for (int x = 0; x < 10; x++) {
        for (int y = 0; y < 10; y++) {
            if (mMovement.X < 0) {
                if (mX - 5 + x >= mPreviousX - 5) {
                    if (mMovement.Y < 0){
                        if (mY - 5 + y >= mPreviousY - 5) continue;
                    } else {
                        if (mY - 5 + y < mPreviousY + 5) continue;
                    }
                }
            } else {
                if (mX - 5 + x < mPreviousX + 5) {
                    if (mMovement.Y < 0) {
                        if (mY - 5 + y >= mPreviousY - 5) continue;
                    } else {
                        if (mY - 5 + y < mPreviousY + 5) continue;
                    }
                }
            }
            mBitmap.setPixel(mX - 5 + x, mY - 5 + y, mColor);
        }
    }

#Colliding snakes
Snakes, being zero dimensional creatures, moving on a two dimensional plane, are faced with complications. Obviously, two snakes can't occupy the same space, so if a snakes collides with the shadow of another it moves to a parallel universe.

For every pixel that is drawn, the algorithm checks the color of the coordinate and if it has been drawn to, a collision has happened.

#Warping snakes
As a defense mechanism, snakes phases out of reality for a moment to leave gaps in its shadow. Other snakes can, with skill, navigate through these small gaps and extend their time in this universe. Highly skilled snake charmers in tune with their snake's frequency can anticipate a phase out and use this no warp through other snakes' solid shadow.