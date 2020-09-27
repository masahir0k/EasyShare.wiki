# 1st app development

"Non-professional programmer can develop apps".<br/>
I read some articles that said anybody can develop apps.<br/>
Even if they are not a professional working in IT company.<br/>
That was in late 2019.<br/>
I put `rails new` in my PC's console, then my 1st `rails` app was made.<br/>
I was moved.<br/>

I have a job in daytime and cannot afford to go to a programming school.<br/>
I selected online learning service such as Udemy.<br/>
`HTML -> CSS(+SCSS) -> rails(+RSpec) -> docker -> Vue.js, Terraform, CircleCI`<br/>
Before and after my day job, I learned them.<br/>

Not going to a school means not having a teacher.<br/>
That takes time to reach a solution, but that taught me a way of self-learning.<br/>
Everyday is a full of endless trial and error to be solved by myself.<br/>
One example is next.<br/>
I made database with some columns in `rails`, they I tried to add new columns by adding them in existed migration file.<br/>
Of course, it caused error.<br/>
The database should be rolled back or have new migration file.<br/>
Error message was becoming my teacher.<br/>

# How to develop what I want and solve errors by multiple reasons

Reading error message experience gave me a skill to overcome to apply new function.<br/>
Developing something in only one language is simple.<br/>
Adding different language makes it complicated.<br/>
It happened when I introduced `RSpec` and `Vue.js` in my app.<br/>

An error caused by one factor is easy to solve, but how about by multiple ones?<br/>
`RSpec` is based on `rails`, but the writing is not same.<br/>
Besides, I was making my app on `docker`.<br/>
That means I cannot simply debug `RSpec` code.<br/>
I need to be in web container and debug code.<br/>
It seems the developers who use `RSpec` with `docker` are not beginners like me.<br/>
It took me some time to combine information about `RSpec` and `docker` to solve the issue.<br/>
It gave me a good experience to solve issues in multiple error factors.<br/>

The case of `Vue.js` is similar as `Rspec` with `docker`.<br/>
This case is about the combination of `Vue.js` and `rails`.<br/>
`Rails` let developers use multiple files to show one web page.<br/>
Also, it can restrict users' action such as not showing posted content until logged in.<br/>
It let `Vue.js` code show in one page but not in another.<br/>
It confused me at first.<br/>
This experience gave me a good insight to solve errors caused by some factors.<br/>

The common method to reach a solution in such situation is to disintegrate possible error factors and keep testing small.<br/>
It's not to test `Vue.js` on `rails` with `docker` container.<br/>
- how about only `HTML` and `Vue.js`?
- How about simple `rails` and `Vue.js`?
- How about simple `rails` and `Vue.js` with `docker`?
- How about `Vue.js` in my `rails` app with `docker`?
It looked taking a lot of time.<br/>
But it actually save time and let me find a solution much easier.<br/>

Currently I'm just enjoying coding in my spare time.<br/>
I hope I can join in a professional developing environment.<br/>




