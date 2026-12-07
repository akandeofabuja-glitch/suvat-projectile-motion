<style>
* { box-sizing: border-box; }
body { margin: 0; font-family: Georgia, 'Times New Roman', serif; color: #1c1c1c; background: #fdfdf8; line-height: 1.65; }
main { max-width: 760px; margin: 0 auto; padding: 28px 20px 48px; }
h1 { font-size: 1.9rem; line-height: 1.25; margin: 0 0 8px; }
h2 { font-size: 1.35rem; margin: 34px 0 10px; border-bottom: 2px solid #d8d8c8; padding-bottom: 6px; }
h3 { font-size: 1.12rem; margin: 24px 0 8px; }
p { margin: 0 0 14px; }
.byline { color: #5a5a5a; font-size: 0.95rem; margin-bottom: 22px; }
.answer { background: #eef4ea; border-left: 4px solid #3d7a2e; padding: 14px 18px; margin: 18px 0 22px; }
.answer p { margin: 0; }
.formula { background: #f4f1e6; border: 1px solid #ddd6bd; padding: 12px 16px; font-size: 1.15rem; text-align: center; margin: 16px 0; }
.example { background: #f2f6fb; border-left: 4px solid #2e5f8a; padding: 12px 16px; margin: 16px 0; }
.example p { margin: 0 0 6px; }
.example p:last-child { margin-bottom: 0; }
.table-wrap { overflow-x: auto; margin: 14px 0; }
table { border-collapse: collapse; width: 100%; min-width: 480px; font-size: 0.95rem; }
th, td { border: 1px solid #c9c9b8; padding: 8px 10px; text-align: left; }
th { background: #e9e7d6; }
ul, ol { margin: 0 0 14px; padding-left: 24px; }
li { margin-bottom: 6px; }
a { color: #1f5fa8; word-break: break-all; }
.more-guides { background: #f7f3e8; border: 1px solid #ddd6bd; padding: 16px 20px; margin-top: 36px; }
.more-guides h2 { border: none; margin-top: 0; }
footer { margin-top: 36px; color: #5a5a5a; font-size: 0.9rem; }
</style>

<main>
<h1>Projectile Motion Explained: Equations, Range, Height and Worked Examples</h1>
<p class="byline">By Maurice Cotterell</p>

<p>A kicked football, a thrown cricket ball and a stone lobbed across a pond all follow the same curved path, and the mathematics that describes that curve is far more approachable than it first looks. The full guide is at <a href="https://suvatequations.co.uk/projectile-motion/">https://suvatequations.co.uk/projectile-motion/</a>. This page works through the idea from the ground up: why the path curves, how to split the launch velocity into two parts, which equations to reach for, and how to answer the three questions every projectile problem asks &mdash; how long it stays in the air, how high it climbs, and how far it lands from where it started.</p>

<div class="answer">
<p><strong>Short answer:</strong> a projectile is any object that moves through the air under gravity alone once it has been launched. Its horizontal motion stays at a steady speed, while its vertical motion slows down, stops at the top and then speeds up again as it falls. With a launch speed u, a launch angle &theta; and gravity g = 9.81 m/s&sup2;, the time of flight is 2u sin&theta; / g, the greatest height is u&sup2; sin&sup2;&theta; / 2g, and the horizontal range is u&sup2; sin 2&theta; / g.</p>
</div>

<h2>What Counts as Projectile Motion</h2>
<p>The moment an object leaves the hand, the foot or the cannon, it becomes a projectile, provided nothing keeps pushing it afterwards. A rocket under power is not a projectile, because its engine keeps adding force, but a ball in mid-air is one, because the only force acting on it is its own weight pulling it downwards. Air resistance does push against real objects, yet in school and college problems it is ignored, so gravity is treated as the only influence and the maths stays clean.</p>
<p>The curved path a projectile traces is called its trajectory, and its shape is a parabola. That shape comes from two motions happening at once, and the single most useful idea in the whole topic is that those two motions do not interfere with each other. Sideways, nothing pushes or pulls the object, so its horizontal speed never changes. Upwards and downwards, gravity acts all the time, so the vertical speed changes steadily by 9.81 m/s every second. Treat the two directions separately, and every projectile problem turns into two short one-direction problems.</p>
<p>Three quantities describe the launch. The launch speed is how fast the object leaves its starting point, measured in metres per second. The launch angle is the angle between the launch direction and the horizontal, measured in degrees. And gravity, g, is 9.81 m/s&sup2; near the surface of the Earth, acting straight down. From those three, everything else can be worked out.</p>

<h2>Splitting the Launch Velocity into Two Parts</h2>
<p>Before any equation can be used, the launch velocity has to be divided into a horizontal part and a vertical part. The horizontal part is u cos&theta;, where cos is the cosine of the launch angle, and the vertical part is u sin&theta;, where sin is the sine of the angle. The horizontal part never changes during the flight, while the vertical part starts at u sin&theta;, shrinks to zero at the highest point, and then grows again in the downward direction.</p>
<p>Take a ball launched at 20 m/s at an angle of 30 degrees above the horizontal. The horizontal part is 20 &times; cos 30&deg; = 20 &times; 0.8660 = 17.32 m/s. The vertical part is 20 &times; sin 30&deg; = 20 &times; 0.5 = 10 m/s. Those two numbers are the starting point for every calculation that follows, and checking them first saves a lot of confusion later, because a wrong split poisons every answer downstream.</p>
<p>Notice what happens at the extremes. Launched flat, at zero degrees, the whole velocity is horizontal and there is no upward part at all, so the object starts falling at once. Launched straight up, at 90 degrees, the whole velocity is vertical and there is no horizontal part, so the object rises and comes straight back down to the same spot. Every angle in between shares the velocity between the two directions, and the balance between them decides the shape of the flight.</p>

<h2>The SUVAT Equations Behind Every Answer</h2>
<p>Projectile motion is solved with the five equations of motion for constant acceleration, usually called the SUVAT equations after the symbols they use: s for displacement, u for initial velocity, v for final velocity, a for acceleration and t for time. Because gravity is constant, these equations apply exactly to the vertical motion, and the horizontal motion is even simpler, since its acceleration is zero.</p>
<div class="table-wrap">
<table>
<tr><th>Equation</th><th>Finds</th><th>Use when you know</th></tr>
<tr><td>v = u + at</td><td>Final velocity</td><td>Initial velocity, acceleration and time</td></tr>
<tr><td>s = ut + &frac12;at&sup2;</td><td>Displacement</td><td>Initial velocity, acceleration and time</td></tr>
<tr><td>v&sup2; = u&sup2; + 2as</td><td>Final velocity</td><td>Initial velocity, acceleration and displacement</td></tr>
<tr><td>s = &frac12;(u + v)t</td><td>Displacement</td><td>Initial and final velocity and time</td></tr>
<tr><td>s = vt &minus; &frac12;at&sup2;</td><td>Displacement</td><td>Final velocity, acceleration and time</td></tr>
</table>
</div>
<p>The trick is picking the equation that contains the unknown you want and the quantities the question has given you, and leaving out the one you do not know. For the vertical direction, substitute a = &minus;g when upward is taken as positive, because gravity pulls the other way. For the horizontal direction, a = 0, so the equations collapse into the simple relation distance = speed &times; time.</p>
<p>Signs deserve care. If upward is positive, then the launch velocity is positive, gravity is negative, and any height above the launch point is positive. If you keep that convention steady from the first line to the last, the signs look after themselves, and a negative answer will mean something pointing downward rather than an arithmetic error.</p>

<h2>Time of Flight: How Long It Stays in the Air</h2>
<p>For a projectile that lands at the same height it was launched from, the time of flight depends only on the vertical part of the launch velocity. The object climbs until its vertical speed reaches zero, which takes u sin&theta; / g seconds, and then it takes exactly the same time to fall back to its starting height. Doubling gives the full time:</p>
<div class="formula">T = 2u sin&theta; / g</div>
<p>Returning to the ball launched at 20 m/s at 30 degrees, its vertical launch speed is 10 m/s. The time to reach the top is 10 &divide; 9.81 = 1.02 s, so the total time in the air is 2 &times; 1.02 = 2.04 s. Or directly: T = 2 &times; 20 &times; 0.5 &divide; 9.81 = 20 &divide; 9.81 = 2.04 s. Either route gives the same result, which is a good check that the arithmetic is right.</p>
<p>A steeper launch keeps the object up longer, because more of its speed points upward. The same 20 m/s launched at 60 degrees would have a vertical part of 20 &times; 0.8660 = 17.32 m/s, giving a flight time of 2 &times; 17.32 &divide; 9.81 = 3.53 s. Launched at 90 degrees, straight up, the flight time would be 2 &times; 20 &divide; 9.81 = 4.08 s, the longest possible for that speed.</p>

<h2>Maximum Height: How High It Climbs</h2>
<p>At the highest point of the flight, the vertical velocity is zero for an instant, and the height reached follows from the third SUVAT equation with v = 0, u replaced by the vertical launch speed, and a = &minus;g. The result is:</p>
<div class="formula">H = u&sup2; sin&sup2;&theta; / 2g</div>
<p>For the ball launched at 20 m/s at 30 degrees, H = 20&sup2; &times; 0.5&sup2; &divide; (2 &times; 9.81) = 400 &times; 0.25 &divide; 19.62 = 100 &divide; 19.62 = 5.10 m. The horizontal speed plays no part in this answer at all, which is why two balls launched at the same angle and speed reach the same height even if one of them is imagined to be travelling sideways faster &mdash; it cannot be, because the launch speed and angle fix both parts at once.</p>
<p>Height grows with the square of the launch speed, so doubling the speed quadruples the height. It also grows with the square of sin&theta;, so height is very sensitive to angle near the vertical and barely changes near the horizontal. A launch at 90 degrees gives the greatest height for a given speed: 20&sup2; &divide; 19.62 = 20.39 m for our 20 m/s ball.</p>

<h2>Horizontal Range: How Far It Lands</h2>
<p>Range is the horizontal distance covered during the time of flight, and since the horizontal speed never changes, range is simply horizontal speed multiplied by time of flight. Combining the two gives the well-known range formula:</p>
<div class="formula">R = u&sup2; sin 2&theta; / g</div>
<p>For the ball launched at 20 m/s at 30 degrees, sin 2&theta; = sin 60&deg; = 0.8660, so R = 400 &times; 0.8660 &divide; 9.81 = 346.41 &divide; 9.81 = 35.31 m. You can check this the long way round too: the horizontal speed is 17.32 m/s and the flight time is 2.04 s, so the distance is 17.32 &times; 2.04 = 35.33 m, which agrees to within rounding. Whenever the two routes agree, you can be confident the answer is right.</p>
<p>The range formula carries a famous result. Since sin 2&theta; reaches its largest value of 1 when 2&theta; = 90&deg;, the greatest range for a given launch speed comes at &theta; = 45&deg;. For the 20 m/s ball, that maximum range is 400 &divide; 9.81 = 40.77 m. Angles either side of 45 degrees give the same range in pairs: 30 degrees and 60 degrees both give 35.31 m, because sin 60&deg; equals sin 120&deg;. That pairing is a useful check in exams, and it explains why a long jumper and a high jumper choose such different take-off angles even though both are projectiles.</p>

<h2>Worked Example: A Ball Kicked at 25 m/s and 40 Degrees</h2>
<p>Putting the three formulas together on one problem shows how they fit. A ball is kicked at 25 m/s at 40 degrees above the horizontal, and we want its time of flight, its greatest height and its range, with the landing at the same height as the kick.</p>
<div class="example">
<p><strong>Step 1 &mdash; split the velocity.</strong> sin 40&deg; = 0.6428 and cos 40&deg; = 0.7660. The horizontal part is 25 &times; 0.7660 = 19.15 m/s. The vertical part is 25 &times; 0.6428 = 16.07 m/s.</p>
<p><strong>Step 2 &mdash; time of flight.</strong> T = 2 &times; 16.07 &divide; 9.81 = 32.14 &divide; 9.81 = 3.28 s.</p>
<p><strong>Step 3 &mdash; maximum height.</strong> H = 16.07&sup2; &divide; (2 &times; 9.81) = 258.24 &divide; 19.62 = 13.16 m.</p>
<p><strong>Step 4 &mdash; range.</strong> R = 19.15 &times; 3.28 = 62.74 m. Checking with the range formula: 25&sup2; &times; sin 80&deg; &divide; 9.81 = 625 &times; 0.9848 &divide; 9.81 = 615.50 &divide; 9.81 = 62.74 m. The two routes agree.</p>
</div>
<p>Notice the order of the work: split first, then time, then height, then range. The time feeds the range, and the vertical speed feeds both the time and the height, so doing the steps in that order means no number is ever needed before it has been calculated.</p>

<h2>Worked Example: A Stone Thrown Straight Up</h2>
<p>When the launch is vertical, the horizontal part vanishes and the problem becomes a straight up-and-down SUVAT exercise. A stone is thrown upward at 15 m/s from ground level. How long does it take to reach the top, how high does it go, and when does it come back down?</p>
<div class="example">
<p><strong>Time to the top.</strong> At the top the velocity is zero, so v = u + at gives 0 = 15 &minus; 9.81t, and t = 15 &divide; 9.81 = 1.53 s.</p>
<p><strong>Greatest height.</strong> Using v&sup2; = u&sup2; + 2as with v = 0 and a = &minus;9.81: 0 = 225 &minus; 19.62s, so s = 225 &divide; 19.62 = 11.47 m.</p>
<p><strong>Return to the ground.</strong> The fall takes the same 1.53 s as the rise, so the stone lands 2 &times; 1.53 = 3.06 s after it was thrown, arriving with a downward speed of 15 m/s, exactly the speed it left with.</p>
</div>
<p>The symmetry is worth remembering: without air resistance, the speed at any height on the way down equals the speed at the same height on the way up, and the time up equals the time down. That symmetry is a quick way to spot an error, because any answer that breaks it needs a second look.</p>

<h2>Worked Example: A Ball Rolled Off a Cliff</h2>
<p>Not every projectile is launched upward. A ball rolls off a flat cliff top at 12 m/s horizontally, and the cliff is 45 m above the ground below. There is no upward part to the launch at all, so the vertical motion starts from rest and the horizontal motion is steady all the way down.</p>
<div class="example">
<p><strong>Time to fall.</strong> Vertically, s = ut + &frac12;at&sup2; with u = 0, s = 45 and a = 9.81 gives 45 = 4.905t&sup2;, so t&sup2; = 45 &divide; 4.905 = 9.17 and t = 3.03 s.</p>
<p><strong>Distance from the cliff base.</strong> Horizontally, distance = 12 &times; 3.03 = 36.35 m.</p>
<p><strong>Speed on landing.</strong> The vertical speed on landing is 9.81 &times; 3.03 = 29.71 m/s downward, while the horizontal speed is still 12 m/s, so the ball is moving much faster downward than sideways when it hits the ground.</p>
</div>
<p>This example shows the independence of the two directions in its purest form. The ball's fall takes exactly the same 3.03 s as a stone simply dropped from the same cliff, and the horizontal speed has no effect on that time whatsoever. Only the height decides how long the fall lasts.</p>

<h2>Projectile Motion and Circular Motion Side by Side</h2>
<p>Projectile motion and circular motion are the two kinds of motion that most often appear together in mechanics questions, and it helps to keep their accelerations straight. A projectile accelerates downward at a constant 9.81 m/s&sup2; whatever it is doing, while an object moving in a circle accelerates toward the centre of the circle at v&sup2;/r, even when its speed never changes. In one case the acceleration is fixed in direction; in the other it keeps turning to point at the centre. The circular motion equations are set out at <a href="https://suvatequations.co.uk/circular-motion-equations/">https://suvatequations.co.uk/circular-motion-equations/</a>.</p>
<p>A quick circular example makes the contrast concrete. A car travels at 15 m/s around a bend with a radius of 25 m. Its centripetal acceleration is v&sup2;/r = 15&sup2; &divide; 25 = 225 &divide; 25 = 9 m/s&sup2; toward the centre of the bend. Checking with angular speed, &omega; = v/r = 15 &divide; 25 = 0.6 rad/s, and a = &omega;&sup2;r = 0.36 &times; 25 = 9 m/s&sup2;, which agrees. That 9 m/s&sup2; is close in size to g, yet it points sideways, not down, and it changes direction continuously as the car goes round the bend.</p>

<h2>Common Mistakes to Avoid</h2>
<ul>
<li><strong>Forgetting to split the velocity.</strong> Using the full launch speed as the vertical speed, or as the horizontal speed, is the most common error. Always split into u cos&theta; and u sin&theta; first.</li>
<li><strong>Mixing up sin and cos.</strong> The vertical part uses sin and the horizontal part uses cos, because the angle is measured from the horizontal. Swapping them gives the wrong pair of numbers.</li>
<li><strong>Using degrees and radians inconsistently.</strong> Make sure the calculator is in degree mode before finding sin or cos of an angle given in degrees.</li>
<li><strong>Getting the sign of g wrong.</strong> If upward is positive, gravity is &minus;9.81 m/s&sup2; in the equations. Forgetting the minus sign makes heights and times come out wrong.</li>
<li><strong>Assuming the range formula works from a cliff.</strong> The range formula R = u&sup2; sin 2&theta; / g only applies when the landing height equals the launch height. From a cliff, work out the fall time first and multiply by the horizontal speed.</li>
<li><strong>Thinking the speed is zero at the top.</strong> Only the vertical part is zero at the highest point. The horizontal part is still there, so the object is still moving.</li>
</ul>

<h2>Frequently Asked Questions</h2>
<h3>What is a projectile?</h3>
<p>A projectile is any object that moves through the air under the force of gravity alone after being launched, with no further push acting on it.</p>
<h3>Why does a projectile follow a curved path?</h3>
<p>Its horizontal speed stays constant while gravity steadily changes its vertical speed, and the combination of steady sideways motion with accelerating vertical motion traces out a parabola.</p>
<h3>What angle gives the greatest range?</h3>
<p>For a launch and landing at the same height, 45 degrees gives the greatest range, because sin 2&theta; is largest when 2&theta; equals 90 degrees.</p>
<h3>Does a heavier projectile fly further?</h3>
<p>No. Mass does not appear in the range, height or time formulas, so two objects launched at the same speed and angle follow the same path when air resistance is ignored.</p>
<h3>What is the velocity at the highest point?</h3>
<p>At the highest point the vertical velocity is zero, but the horizontal velocity is unchanged, so the speed there equals the horizontal part of the launch velocity, u cos&theta;.</p>

<div class="more-guides">
<h2>More guides</h2>
<p>More from SUVAT Equations: our physics guide on <a href="https://suvat-final-velocity-equation-ce956d.gitlab.io/">GitLab Pages</a>.</p>
</div>

<footer>
<p>By Maurice Cotterell. SUVAT Equations is a free physics education site covering the equations of motion, with worked examples for learners and teachers.</p>
</footer>
</main>
