## INSTALL
    npm install --save-dev 
    gulp gulp-uglify gulp-concat gulp-sass 
    gulp-minify-css gulp-connect gulp-imagemin 
    grunt-hazy gulp-changed del

## PLUGIN
### OBFUSCATOR(PHP/JS)
    https://www.npmjs.com/package/grunt-hazy

## Gulpfile.js

    /**
     * 플러그인 변수 선언
     */
    var gulp      = require('gulp'),
        uglify    = require('gulp-uglify'),    
        concat    = require('gulp-concat'),
        sass      = require('gulp-sass'),
        minificss = require('gulp-minify-css'),
        connect   = require('gulp-connect'),
        imagemin  = require('gulp-imagemin'),
        changed   = require('gulp-changed'),
        del       = require('del');
    
    /**
     * 배포위치 개발(PUBLIC) / 운영 (PULBIC)
     */
    var devsrc = 'static_dev',
        pubsrc = 'static',
        paths  = 
        {
            "dev" :
            {
                "js"         : devsrc + '/js/*.js',
                "js_vendor"  : devsrc + '/js/vendor/*.js',
                "css"        : devsrc + '/css/*.css',
                "css_vendor" : devsrc + '/css/vendor/*.css',
                "img"        : devsrc + '/img/*+(png|jpg|gif)'
            },
            "pub" :
            {
                "js"         : pubsrc + '/js',
                "js_vendor"  : pubsrc + '/js/vendor',
                "css"        : pubsrc + '/css',
                "css_vendor" : pubsrc + '/css/vendor',
                "img"        : pubsrc + '/img'
            }
        };
    
    /**
     * 배포 전 운영(PUBLIC) 파일 삭제
     */
    gulp.task
    (
        'clean', function()
        {
            del([pubsrc + '/*']);
        }
    );
    
    
    gulp.task
    (
        'gulp_js', function()
        {
            gulp.src(paths.dev.js)
                .pipe(uglify())
                .pipe(concat('combined.js'))
                .pipe(gulp.dest(paths.pub.js));
        }
    );
    
    gulp.task
    (
        'gulp_js_vendor', function()
        {
            gulp.src(paths.dev.js_vendor)
                .pipe(uglify())
                .pipe(concat('combined_vendor.js'))
                .pipe(uglify())
                .pipe(gulp.dest(paths.pub.js_vendor));
        }
    );
    
    gulp.task
    (
        'gulp_css', function()
        {
            gulp.src(paths.dev.css) 
                .pipe(minificss()) 
                .pipe(concat('combined.css')) 
                .pipe(gulp.dest(paths.pub.css));
        }
    );
    
    gulp.task
    (
        'gulp_css_vendor', function()
        {
            gulp.src(paths.dev.css_vendor) 
                .pipe(minificss()) 
                .pipe(concat('combined_vendor.css')) 
                .pipe(gulp.dest(paths.pub.css_vendor));
        }
    );
    
    gulp.task
    (
        'gulp_imagemin', function()
        {
            gulp.src(paths.dev.img) 
                .pipe(changed(paths.pub.img)) 
                .pipe(imagemin()) 
                .pipe(gulp.dest(paths.pub.img)); 
        }
    );
    
    gulp.task
    (
        'serverConnect', function()
        {
            connect.server({
                root : pubsrc,
                livereload : true,
                port : 8001
            });
        }
    );
    
    gulp.task
    (
        'gulp_watch', function()
        {
            gulp.watch(paths.dev.js,  ['gulp_js']);
            gulp.watch(paths.dev.js_vendor,  ['gulp_js_vendor']);
            gulp.watch(paths.dev.css, ['gulp_css']);
            gulp.watch(paths.dev.css_vendor, ['gulp_css_vendor']);
            gulp.watch(paths.dev.img, ['gulp_imagemin']);
        }
    );
    
    gulp.task
    (
        'dev',
        [
            'clean'
           ,'gulp_js'
           ,'gulp_js_vendor'
           ,'gulp_css'
           ,'gulp_css_vendor'
           ,'gulp_imagemin'
           ,'gulp_watch'
        ]
    );

    