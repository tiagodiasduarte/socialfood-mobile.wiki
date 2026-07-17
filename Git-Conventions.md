# Branching & Pull Request Conventions

## Branch naming                                                                                                                                                                                                                       
                                                                                                                                                                                                                                         
Format:
                                                                                                                                                                                                                                
`<type>/<short-description> `                                                                                                                                                                                                          
                                                                                                                                                                                                                                         
  **Types:**                                                                                                                                                                                                                             
 | Type       | Use for                                  |                                                                                                                                                                              
 |------------|-------------------------------------------|                                                                                                                                                                             
 | `feature`  | New functionality                          |                                                                                                                                                                            
 | `fix`      | Bug fixes                                  |                                                                                                                                                                            
 | `hotfix`   | Urgent production fixes                    |                                                                                                                                                                            
 | `chore`    | Tooling, dependencies, CI, config          |                                                                                                                                                                            
 | `refactor` | Code changes with no behavior change       |                                                                                                                                                                            
 | `docs`     | Documentation only                         |                                                                                                                                                                            
 | `test`     | Test-only changes                          |

 **Examples:**                                                                                                                                                                                                                          
  - `feature/guide-photo-upload`                                                                                                                                                                                                         
  - `fix/session-token-refresh`                                                                                                                                                                                                          
  - `chore/bump-target-sdk-37`                                                                                                                                                                                                           
                                                                                                                                                                                                                                         
  Use lowercase, hyphen-separated words. Keep the description short and specific.                                                                                                                                                        
                                                                                                                                                                                                                                         
  ## Pull request titles                                                                                                                                                                                                                 
                                                                                                                                                                                                                                         
  Follow [Conventional Commits](https://www.conventionalcommits.org/) format:  
                                                                                                                                                          
  `<type>(<scope>): <short summary>`                                                                                                                                                                                                       
                                                                                                                                                                                                                                         
 **Examples:**                                                                                                                                                                                                                          
 - `feat(guides): add photo upload to guide editor`                                                                                                                                                                                     
 - `fix(auth): refresh token on 401 instead of forcing re-login`                                                                                                                                                                        
 - `chore(ci): add tests workflow` 

## Pull request description template                                                                                                                                                                                                   
                                                                                                                                                                                                                                         
  ```markdown                                                                                                                                                                                                                            
  ## Summary                                                                                                                                                                                                                             
  <!-- What does this PR do and why? -->                                                                                                                                                                                                 
                                                                                                                                                                                                                                         
  ## Changes                                                                                                                                                                                                                             
  -                                                                                                                                                                                                                                      
                                                                                                                                                                                                                                         
  ## Test plan                                                                                                                                                                                                                           
  - [ ]                                                                                                                                                                                                                                  
                                                                                                                                                                                                                                         
## Screenshots (if UI change)                                                                                                                                                                                                          
                                                                                                                                                                                                                                         
Branch protection                                                                                                                                                                                                                      
                                                                                                                                                                                                                                         
main and development require:                                                                                                                                                                                                          
 - Pull requests before merging (no direct pushes)                                                                                                                                                                                      
 - Passing CI status checks                                                                                                                                                                                                             
 - No force pushes or deletions    
