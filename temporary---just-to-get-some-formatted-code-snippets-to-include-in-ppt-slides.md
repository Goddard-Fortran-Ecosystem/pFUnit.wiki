```fortran
module MyTests
  use funit
contains
  @test
  subroutine test_square()
      @assertEqual(9, square(3.))
  end subroutine test_square()
end module MyTests
```

