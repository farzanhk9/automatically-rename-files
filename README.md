import os

def rename_files_in_directory(directory, prefix, start_number=1, file_extension="jpg"):
    """
    Renames all files in the specified directory by adding a prefix and numbering them sequentially.
    
    :param directory: The path of the directory where files are located.
    :param prefix: The prefix to be added to each file name.
    :param start_number: The starting number for renaming (default is 1).
    :param file_extension: The file extension to filter (default is "jpg").
    """
    # Check if the directory exists
    if not os.path.exists(directory):
        print("Error: The directory does not exist.")
        return
    
    # List all files in the directory
    files = [f for f in os.listdir(directory) if f.lower().endswith(file_extension)]
    
    if not files:
        print(f"No {file_extension} files found in the directory.")
        return
    
    # Sort the files to ensure consistent renaming order
    files.sort()

    for i, file in enumerate(files, start=start_number):
        # Generate the new file name
        new_name = f"{prefix}_{i:03d}.{file_extension}"
        old_file_path = os.path.join(directory, file)
        new_file_path = os.path.join(directory, new_name)
        
        # Rename the file
        os.rename(old_file_path, new_file_path)
        print(f"Renamed: {file} -> {new_name}")
    
    print("File renaming completed.")

# Example usage:
directory = input("Enter the directory path: ").strip()  # e.g., 'C:/Users/YourName/Pictures'
prefix = input("Enter the prefix for the files: ").strip()  # e.g., 'Vacation'
file_extension = input("Enter the file extension (e.g., jpg, png): ").strip()  # e.g., 'jpg'

# Start renaming files
rename_files_in_directory(directory, prefix, start_number=1, file_extension=file_extension)
