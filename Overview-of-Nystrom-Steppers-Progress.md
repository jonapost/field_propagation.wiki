Several classes have been written:

MagIntegratorStepperByTime: A template wrapper class with template parameter a Stepper class and output a stepper which integrates with respect to time (instead of arc length), and in variables position and velocity (instead of position and momentum). This was necessary at this stage because Nystrom methods are not applicable to systems integrated with respect to arclength. 

Mag_UsualEqRhs_byTime: a derived class of G4Mag_EqRhs. To implemement integration by time using the class above, you have to divide by mass within each function evaluation. This class implements this.

Two new Nystrom steppers: An order 3 ChawlaSharmaRKNstepper, and an order 4 FineRKNG34 stepper. The Chawla stepper was used primarily to develop the above two classes. The FineRKNG34 stepper can be used to implement interpolation (or dense output) in the following way:

Created an Interpolant class: You feed its constructor the values y_{n}
 , y_{n}'
 , y_{n}''
 , y_{n+1}
 , ... , y_{n+1}''
  (the second derivatives come from the function evaluations of course), and the step size h
  (in time), and it initializes the coefficients of a polynomial which should interpolate the solution points for values \xi h
 , for 0\le\xi\le1
 , to order O\left(h^{6}\right)
 . This is greater than the order of the FineRKNG34 method (what does this mean? Is the interpolant demoted to order 4?) You can reintialize the interpolant, or create multiple interpolant instances.

We also wanted to be able to record a trajectory history of a path for testing purposes. To do this I modified G4ChordFinder to contain a 2D array, array_buffer[], of a rather large size (1,000,000 doubles I think), and I just stored the values sequentially in this array. If we were going to do this for the final product I should probably implement this with blocks of smaller array sizes, and use a linked list on those blocks.

We need to be able to tell if the interpolating polynomial initialized by Interpolant is performing well. To do this I created another class, ErrorComputer. ErrorComputer takes two different trajectory histories, arrayA and arrayB, and attempts to say how well the history giving in arrayB approximates the history in arrayA. (arrayA was meant to be a fairly accurate high order stepper, while arrayB is supposed to be either Chawla or Fine's stepper.) 

I had written a small program, compareByTime, to interface with a stepper. It only deals with the stepper (not with an integration driver, chordfinder or field propagator - its very low level). For this program the time values for each row of arrayA and arrayB are the same, so there is no point to test interpolation in this case. So I modified testPropagateMagField to handle two steppers (through the template wrapper class MagIntegratorStepperByTime) and store the arrays array_buffer[] used by the modified ChordFinder class. Since ChordFinder's AccurateAdvance and OneGoodStep() methods can alter the step size taken, the time values for each row of arrayA and arrayB are not the same (maybe except for a few values). So it makes sense to try the interpolant on this setup.

I am right now at the point of interpreting how well the interpolant is doing.