
The following F77 is for help with debugging via write(print) statements. Normal use:
```
print_acc(array,num_elements_to_print,'desc',1)
```
If the code was compiled with OpenACC enabled, this will automatically update the host with the devices copy of `array` and print those values. If the code was compiled without OpenACC, it will simply print the CPU's data. The goal of this routine is to allow one to simply recompile the code with and without OpenACC and diff the output files to see where the code starts to get the wrong answer.

You can pass the final argument (`mode`) as 0 to NOT update the host when compiling with OpenACC. This argument has no effect on code compiled without OpenACC.

```fortran
      subroutine print_acc(a,n,text,mode)
      include 'SIZE'
      integer n,i,mode
      real    a(n)
      character*4 text

#ifdef _OPENACC
!$ACC update host(a) if (mode.eq.1)  !copies the data from device to host, only if mode=1 and it was compiled with acc
#endif
      if (nid.eq.0) then
          do i=1,n
             write(6,10) text,i,a(i)
          enddo
  10  format(a4,i,1p1e15.4)
      endif

      return
      end
```