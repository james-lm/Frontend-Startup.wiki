

```
<ul class="social-media">
    <li class="twitter">
        <a href="#">
            <i class="icon icon-twitter"></i>
        </a>
    </li>

    <li class="facebook" >
        <a href="#">
            <i class="icon icon-facebook"></i>
        </a>
    </li>

    <li class="youtube">
        <a  href="#">
            <i class="icon icon-youtube"></i>
        </a>
    </li>

</ul>

```

.correct styling

```
.social-media {
  .....
  
  > li {
     ....
     > a {
         ...

         .icon {
             .....
         }
     }

     &.facebook {
        > a {

        }
     }


     &.twitter {
        > a {
        
        }
     }

     ....
  }  
}


```