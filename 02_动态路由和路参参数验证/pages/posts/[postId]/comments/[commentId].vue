<template>
    <div>
        帖子评论页
        <div>帖子ID：{{ $route.params.postId }}</div>
        <div>评论ID：{{ $route.params.commentId }}</div>
        <div>查询参数： {{ $route.query }}</div>
    </div>
</template>