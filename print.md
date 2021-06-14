#### 4

```c
struct proc_dir_entry {
	const char *name; // имя виртуального файла
	mode_t mode; // режим доступа
	uid_t uid; // уникальный номер пользователя — владельца файла
	uid_t uid; // уникальный номер группы, которой принадлежит файл
	struct inode_operations *proc_iops; // функции-обработчики операций с inode
	struct file_operations *proc_fops; // функции-обработчики операций с файлом
	struct proc_dir_entry *next, *parent, *subdir;
	...
	read_proc_t *read_proc; // функция чтения из /proc
	write_proc_t *write_proc; // функция записи в /proc
	void *data; // Указатель на локальные данные
	atomic_t count; // счетчик ссылок на файл
	...
};
```
функции для работы с элементами /proc
```c
#include <linux/types.h>
#include <linux/fs.h>

extern struct proc_dir_entry *proc_create_data(const char *, umode_t, struct 	proc_dir_entry *, const struct file_operations *, void *);
struct proc_dir_entry *proc_create(const char *name, umode_t mode, struct proc_dir_entry *parent, const struct file_operations *proc_fops);
```

file_operations (версия 5.4)(мейби лучше найти которую нам давали, если нам давали)
```c
struct file_operations {
	struct module *owner;
	loff_t (*llseek) (struct file *, loff_t, int);
	ssize_t (*read) (struct file *, char __user *, size_t, loff_t *);
	ssize_t (*write) (struct file *, const char __user *, size_t, loff_t *);
	...
	int (*open) (struct inode *, struct file *);
	int (*flush) (struct file *, fl_owner_t id);
	int (*release) (struct inode *, struct file *);
	...
	int (*lock) (struct file *, int, struct file_lock *);
	...
};
```


#### 6

```c
struct file_system_type {
	const char *name; // Название файловой системы.
	...
	// mount - Ф-ция, которая вызывается при монтировании ФС.
	struct dentry *(*mount) (struct file_system_type *type, int flags, const char *dev, void *data);  
	void (*kill_sb) (struct super_block *); // Ф-ция, которая вызывается при размонтировании ФС.
	struct module *owner;  // Счетчик ссылок на модуль. Необходим для предотвращения выгрузки используемого модуля.
	struct file_system_type * next;
	...
};
```
super_operations

```c
struct super_operations {
	struct inode *(*alloc_inode)(struct super_block *sb); /*создает и инициализирует новый объект inode, связанного с суперблоком*/
	void (*destroy_inode)(struct inode *); /*уничтожает inode*/
	void (*free_inode)(struct inode *);
	void (*dirty_inode) (struct inode *, int flags);
	int (*write_inode) (struct inode *, struct writeback_control *wbc);
	int (*drop_inode) (struct inode *);
	void (*evict_inode) (struct inode *);
	void (*put_super) (struct super_block *);
	int (*sync_fs)(struct super_block *sb, int wait);
	int (*freeze_super) (struct super_block *);
	int (*freeze_fs) (struct super_block *);
	int (*thaw_super) (struct super_block *);
	int (*unfreeze_fs) (struct super_block *);
	int (*statfs) (struct dentry *, struct kstatfs *);
	int (*remount_fs) (struct super_block *, int *, char *);
	void (*umount_begin) (struct super_block *);
	int (*show_options)(struct seq_file *, struct dentry *);
	int (*show_devname)(struct seq_file *, struct dentry *);
	int (*show_path)(struct seq_file *, struct dentry *);
	int (*show_stats)(struct seq_file *, struct dentry *);
#ifdef CONFIG_QUOTA
	ssize_t (*quota_read)(struct super_block *, int, char *, size_t, loff_t);
	ssize_t (*quota_write)(struct super_block *, int, const char *, size_t, loff_t);
	struct dquot **(*get_dquots)(struct inode *);
#endif
	int (*bdev_try_to_free_page)(struct super_block*, struct page*, gfp_t);
	long (*nr_cached_objects)(struct super_block *, struct shrink_control *);
	long (*free_cached_objects)(struct super_block *, struct shrink_control *);
};
```