      
      ```fortran
      subroutine print_acc(a,n,text,mode)
      include 'SIZE'
      integer n,i,mode
      real    a(n)
      character*4 text

#ifdef _OPENACC
!$ACC update host(a) if (mode.eq.1)  !copies the data from device to host  
#endif
c     if (nid.eq.0) write(6,*) text,(a(i),i=300,n) ! prints data on host
      if (nid.eq.0) then
          do i=1,n
             write(6,10) text,i,a(i)
          enddo
  10  format(a4,i,1p1e15.4)
      endif

      return
      end
```