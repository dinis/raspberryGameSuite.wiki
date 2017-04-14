Create a new version step by step:
1. Agree in making a new version from develop
2. Checkout develop and synchronize it with origin
3. Checkout master and synchronize it with origin
4. Merge develop to master, should be fastforward
5. In the same commit as merge, change all versions to the right one
6. Commit
7. Add tag to commit
8. Push commit to origin with tag
9. Change version in develop and commit it