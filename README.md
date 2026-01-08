# PRODIGY_Cybersecurity_Task2
from PIL import Image

def encrypt_image(image_path, key):
    img = Image.open(image_path)
    pixels = img.load()

    for i in range(img.width):
        for j in range(img.height):
            r, g, b = pixels[i, j]
            pixels[i, j] = (r ^ key, g ^ key, b ^ key)

    img.save("encrypted.png")
    print("Image encrypted successfully")


def decrypt_image(image_path, key):
    encrypt_image(image_path, key)  # XOR reverses itself


key = 123
encrypt_image("input.png", key)
decrypt_image("encrypted.png", key)
