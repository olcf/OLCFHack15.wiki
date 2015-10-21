```fortran
      SUBROUTINE ADD2(A,B,N)                                                 
      DIMENSION A(N),B(N)                                                    

      logical is_present,acc_is_present                                     
      is_present = (acc_is_present(A,1).and.                                
     $     acc_is_present(b,1))                                             
                            
!$ACC DATA PRESENT(A,B) if(is_present)                                       
!$ACC PARALLEL LOOP if(is_present)                                           
      DO 200 I=1,N                                                           
         A(I)=A(I)+B(I)                                                      
  200 CONTINUE                                                               
!$ACC END PARALLEL LOOP                                                      
!$ACC END DATA                                                               
      RETURN                                                                 
      END                             
```