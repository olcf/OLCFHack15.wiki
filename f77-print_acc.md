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