# Elegant Theme [![npm version](https://badge.fury.io/js/jsonresume-theme-elegant.svg)](http://badge.fury.io/js/jsonresume-theme-elegant)

Responsive theme for [JsonResume](https://jsonresume.org/) inspired by card layouts.

[Theme Preview](http://themes.jsonresume.org/theme/elegant)

### Markdown Supported
Supported in the following properties `resume.basics.summary`, `work[0].summary`, `work[0].highlights`, `work[0].positions[0].summary`, `work[0].positions[0].highlights`, `projects[0].summary`, `projects[0].highlights`, `education[0].courses`, `volunteer[0].summary`, `volunteer[0].highlights`, `awards[0].summary`, `publications[0].summary`, `references[0].reference`, `skills[0].keywords`. If you have any other use case, please raise an issue

### Work Experience - Multiple Positions
The theme supports both traditional work experience format and a new format that allows multiple positions under the same company, ideal for showing career progression within organizations.

#### Traditional Format (still supported)
```json
{
  "work": [
    {
      "position": "Software Developer",
      "name": "Tech Company",
      "url": "https://techcompany.com",
      "startDate": "2020-01-01",
      "endDate": "2023-12-31",
      "summary": "Led development of cloud-native applications",
      "highlights": [
        "Implemented microservices architecture",
        "Reduced deployment time by 50%"
      ]
    }
  ]
}
```

#### New Multi-Position Format
```json
{
  "work": [
    {
      "name": "Tech Company",
      "url": "https://techcompany.com",
      "positions": [
        {
          "title": "Senior Software Developer",
          "startDate": "2022-01-01",
          "endDate": "2023-12-31",
          "summary": "Led development team and architecture decisions",
          "highlights": [
            "Mentored 5 junior developers",
            "Architected microservices handling 1M+ requests/day"
          ]
        },
        {
          "title": "Software Developer",
          "startDate": "2020-01-01", 
          "endDate": "2021-12-31",
          "summary": "Developed core product features",
          "highlights": [
            "Improved API response time by 30%",
            "Led migration from monolith to microservices"
          ]
        }
      ]
    }
  ]
}
```

**Benefits of Multi-Position Format:**
- Shows career progression within the same company
- Groups related experience under one employer
- Maintains chronological order of positions
- Company name and URL displayed once at the top
- Visual separation between different positions
- Fully backward compatible with existing resumes

### Social Profiles
The profiles are shown in the order in which they are specified in the `basics.profiles` array. By default, only 5 profiles are shown & others are revealed on demand.

![Profile Section](https://raw.githubusercontent.com/mudassir0909/jsonresume-theme-elegant/master/screenshots/profile.png)

#### Supported Profiles
* angellist
* behance
* bitbucket
* blogger
* codepen
* dribbble
* dribble
* exercism
* facebook
* flickr
* foursquare
* github
* gitlab
* googleplus
* gratipay
* hackernews
* instagram
* lastfm
* linkedin
* medium
* meetup
* pinterest
* reddit
* skype
* soundcloud
* spotify
* stackexchange
* stackoverflow
* telegram
* tumblr
* twitter
* vimeo
* youtube

### Credits
* Thank you [contributors](https://github.com/mudassir0909/jsonresume-theme-elegant/graphs/contributors) for your pull requests
* Floating Menu: inspired by [Smart Fixed Navigation](http://codyhouse.co/demo/smart-fixed-navigation/index.html)

### Contributing
```
$ npm install -g grunt
$ npm install -g pug-cli
$ git clone https://github.com/mudassir0909/jsonresume-theme-elegant.git
$ cd jsonresume-theme-elegant
$ npm install
$ grunt watch // watches for file changes in *.pug & *.less
$ grunt exec:run_server // Do this in a new terminal tab to run node server
```

Visit [http://localhost:8888](http://localhost:8888) to see the theme in action.

[![Throughput Graph](https://graphs.waffle.io/mudassir0909/jsonresume-theme-elegant/throughput.svg)](https://waffle.io/mudassir0909/jsonresume-theme-elegant/metrics)

##### Testing JSON changes
You can test your changes by updating `resume.json` file inside `node_modules/resume-schema/` folder. You might want to rerun `grunt exec:run_server` whenever you make any changes to `resume.json`

##### Updating Styles
All the LESS files are organized under the folder `assets/less/`. Please go through the comments inside `theme.less` to find out which file to put your LESS changes. Grunt compiles `assets/less/theme.less` to `assets/css/theme.css` which is used eventually in the theme.

**_Please Do not make any changes inside `assets/css/theme.css`_**

##### Updating Javascript
All the javascript changes go into `index.js` which is responsible for rendering the theme.

##### Adding a new icon
Visit this [wiki page](https://github.com/mudassir0909/jsonresume-theme-elegant/wiki/Adding-a-new-icon)

### Roadmap

[https://github.com/mudassir0909/jsonresume-theme-elegant/labels/enhancement](https://github.com/mudassir0909/jsonresume-theme-elegant/labels/enhancement)
