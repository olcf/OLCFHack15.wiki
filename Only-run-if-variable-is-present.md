Below is an example of a routine that will run on the GPU if the data is present, otherwise it will run on the CPU. We only check for the first element of the array in this instance.
```fortran
      SUBROUTINE ADD2(A,B,N)                                                 
      DIMENSION A(N),B(N)                                                    

      logical is_present,acc_is_present                                     
      is_present = (acc_is_present(A,1).and.                                
     $     acc_is_present(B,1))                                             
                            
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