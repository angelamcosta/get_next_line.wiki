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
- [Concepts](#concepts)
- [The functions](#the-functions)
  - [get_next_line](#get_next_line)

# Concepts

## What is a FD and how do I obtain it

FD or file descriptor is an identifier for a process or other input/output resources. To get an fd for a file we can for instance use the C open() function, which, as per stated in the manual:

> On success, open(), openat(), and creat() return the new file descriptor (a nonnegative integer). On error, -1 is returned and [errno](https://man7.org/linux/man-pages/man3/errno.3.html) is set to indicate the error.

This ```fd``` value tipically can range from 0 to FOPEN_MAX, where FOPEN_MAX is a macro that The C standard says that:

> expands to an integer constant expression that is the minimum number of files that the implementation guarantees can be open simultaneously.

## Reading a line and when does a line stops

After we make sure we have a valid fd (greater than 0 and smaller or equal to FOPEN_MAX), we have then to make sure our BUFFER_SIZE is valid. For the prototype ``` ssize_t read(int fd, void *buf, size_t count);```, the manual says that:

> read() attempts to read up to _count_ bytes from file descriptor fd into the buffer starting at buf.

In our case, _count_ will be our BUFFER_SIZE (in our header we will specify a default value for it, but during evaluation this value can be modified to whatever). So then we procede to read until we can find the end of a line. We know the end of the line was reached (or maybe even surpassed, depending on how many characters we've read), if in our *buf we have present a ```\n```.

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