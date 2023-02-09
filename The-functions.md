# Introduction

To solve the challenge that the project subject presents, i've created the following functions:

```c
char	*get_next_line(int fd);
char	*ft_strjoin(char *s1, char *s2);
size_t	ft_strlen(char *s);
int	ft_clean(char *str);
```

**‼️NOTE:** As per stated in the subject, the _get_next_line.c_ file can only contain the ```char	*get_next_line(int fd);``` function, any auxiliary functions need to be created in the _get_next_line_utils.c_ file (the same applies to the bonus part of the project).


# Table of Contents

- [Introduction](#introduction)
- [The functions](#the-functions)
  - [get_next_line](#get_next_line)
    - [What is a FD and how do I obtain it](#what-is-a-fd-and-how-do-i-obtain-it)
    - [Reading a line and when does a line stops](reading-a-line-and-when-does-a-line-stops)
  - [ft_strjoin and ft_strlen](#ft_strjoin-and-ft_strlen)
  - [ft_clean](#ft_clean)
  - [get_next_line_bonus](#get_next_line_bonus)

# The functions

## get_next_line

```c
char	*get_next_line(int fd)
{
	static char	line[BUFFER_SIZE + 1];
	char		*next_line;
	int			i;

	if (fd < 0 || BUFFER_SIZE < 1 || FOPEN_MAX < fd)
		return (NULL);
	next_line = ft_strjoin(0, line);
	if (ft_clean(line) > 0)
		return (next_line);
	i = read(fd, line, BUFFER_SIZE);
	if (i < 0)
	{
		free(next_line);
		return (NULL);
	}
	while (i > 0)
	{
		next_line = ft_strjoin(next_line, line);
		if (ft_clean(line) > 0)
			break ;
		i = read(fd, line, BUFFER_SIZE);
	}
	return (next_line);
}
```

### What is a FD and how do I obtain it

FD or file descriptor is an identifier for a process or other input/output resources. To get an fd for a file we can for instance use the C open() function, which, as per stated in the manual:

> On success, open(), openat(), and creat() return the new file descriptor (a nonnegative integer). On error, -1 is returned and [errno](https://man7.org/linux/man-pages/man3/errno.3.html) is set to indicate the error.

This ```fd``` value tipically can range from 0 to FOPEN_MAX, where FOPEN_MAX is a macro that The C standard says that:

> expands to an integer constant expression that is the minimum number of files that the implementation guarantees can be open simultaneously.

### Reading a line and when does a line stops

After we make sure we have a valid fd (greater than 0 and smaller or equal to FOPEN_MAX), we have then to make sure our BUFFER_SIZE is valid. For the prototype ``` ssize_t read(int fd, void *buf, size_t count);```, the manual says that:

> read() attempts to read up to _count_ bytes from file descriptor fd into the buffer starting at buf.

In our case, _count_ will be our BUFFER_SIZE (in our header we will specify a default value for it, but during evaluation this value can be modified to whatever). So then we procede to read until we can find the end of a line. We know the end of the line was reached (or maybe even surpassed, depending on how many characters we've read), if in our *buf we have present a ```\n```.

**‼️NOTE:** Remember that, when reading, an error can occur and it can return a negative value. If that happens, as per stated on subject (we can have NO memory leaks), we have to free all allocated memory and return NULL.

If we for example have a BUFFER_SIZE of 10 and read the following line ```abc\ndenf\ng```, we can't return anything else other than what's before the FIRST ```\n``` (and including it). So we will return our next_line but keep in our static everything that was read after that new line. We also don't have to read if our static already have a new line in it, i.e. our next_line would be equal to ```abc\n``` and our static variable would be ```denf\ng```. When our get_next_line function was called again, we would already have a ```\n``` in our static, thus we wouldn't need to read, just to return ```denf\n``` as our next_line. Now on the third call of get_next_line we would simply have ```g``` in our static and no new line, but we still need to save it to our next_line variable before starting to read again.

## ft_strjoin and ft_strlen

```c
char	*ft_strjoin(char *s1, char *s2)
{
	char	*joined;
	int		i;
	int		j;

	if (s2[0] == '\0')
		return (0);
	joined = (char *)malloc(sizeof(char) * (ft_strlen(s1) + ft_strlen(s2) + 1));
	if (!joined)
		return (0);
	i = 0;
	while (s1 && s1[i])
	{
		joined[i] = s1[i];
		i++;
	}
	j = 0;
	while (s2 && s2[j] && s2[j] != '\n')
		joined[i++] = s2[j++];
	if (s2[j] == '\n')
		joined[i++] = '\n';
	joined[i] = '\0';
	if (s1)
		free(s1);
	return (joined);
}
```

```c
size_t	ft_strlen(char *s)
{
	size_t	i;

	i = 0;
	while (s && s[i] && s[i] != '\n')
		i++;
	if (s && s[i] == '\n')
		i++;
	return (i);
}
```

Those modified versions of strjoin and strlen are only different in the sense that we don't have to go beyond the ```\n``` if we ever found one, so there is this added break for the iterations. This is because we only want to malloc and return the string until we find a ```\n```, except when we don't have one, i.e. we are on the last line. If there is anything left in our line read, we have the ft_clean function to deal with the cleanup of the static.

## ft_clean

```c
int	ft_clean(char *str)
{
	int	i;
	int	j;
	int	is_nl;

	i = 0;
	j = 0;
	is_nl = 0;
	while (str[i])
	{
		if (is_nl)
			str[j++] = str[i];
		if (str[i] == '\n')
			is_nl = 1;
		str[i++] = '\0';
	}
	return (is_nl);
}
```

The purpose of this function is to clean our static so that we can keep using it to read our file or, if we have a ```\n```, clean up until the new line and keep the rest of what was read for the next iteration of the get_next_line function.

## get_next_line_bonus

```c
char	*get_next_line(int fd)
{
	static char	line[FOPEN_MAX][BUFFER_SIZE + 1];
	char		*next_line;
	int			i;

	if (fd < 0 || BUFFER_SIZE < 1 || FOPEN_MAX < fd)
		return (0);
	next_line = ft_strjoin(0, line[fd]);
	if (ft_clean(line[fd]) > 0)
		return (next_line);
	i = read(fd, line[fd], BUFFER_SIZE);
	if (i < 0)
	{
		free(next_line);
		return (NULL);
	}
	while (i > 0)
	{
		next_line = ft_strjoin(next_line, line[fd]);
		if (ft_clean(line[fd]) > 0)
			break ;
		i = read(fd, line[fd], BUFFER_SIZE);
	}
	return (next_line);
}
```


Since we've decided to use a static variable to deal with the buffer, the bonus is pretty easy to solve. The main difference is that our static is now a multidimensional array, so our get_next_line function is sligthly modified to access the array in the fd position that is being passed.