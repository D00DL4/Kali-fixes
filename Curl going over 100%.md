## curl going over 100%                                                                    
                                                                                               
    happens cuz curl just uses the `content-length` header from the server to calc the `%`. if 
    the server sends a smaller number than the actual size (server bug, proxy/cdn messing with 
    gzip, weird `-C -` resume etc) it just keeps downloading past 100%                         
                                                                                               
    ### quick check                                                                            
    ```bash                                                                                    
    curl -v -o test "<url>" && ls -l test                                                      
                                                                                               
  notes                                                                                        
                                                                                               
  • usually the file is fine, just check sha256sum if u have it                                
  • if it seems like a curl bug try updating it:                                               
    sudo apt update && sudo apt install curl                                                   
                                                                                               
  • or try adding --http1.1    
