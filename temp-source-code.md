```fortran
! Implementation
module MySUT
   implicit none
   private
   public :: square

contains

   real function square(x)
      real, intent(in) :: x
      square = x**2
   end function

end module
```
