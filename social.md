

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
          &:hover {....
        }
     }


     &.twitter {
        > a {
          &:hover {....
        }
     }

     ....
  }  
}


```

**wrong**
```
li a:hover{
  color: #38c0dd;
}

a.twitter:hover {
  background-color: #55acee;
}

a.facebook:hover {
  background-color: #3f5a94;
}

a.youtube:hover {
  background-color: #e62117;
}
```