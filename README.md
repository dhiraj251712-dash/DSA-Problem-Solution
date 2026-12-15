# DSA-Problem-Solution
#include <stdio.h>

#define MAX 5

int front = -1;
int rear = -1;
int q[MAX];

void inputQueue(int data)
{
    if (rear == MAX - 1)
    {
        if (front > 0)
        {
            int j = 0;
            for (int i = front; i <= rear; i++)
            {
                q[j] = q[i];
                j++;
            }

            rear = rear - front;
            front = 0;
        }
        else
        {
            printf("Queue Overflow\n");
            return;
        }
    }

    if (front == -1)
    {
        front = rear = 0;
    }
    else
    {
        rear++;
    }

    q[rear] = data;
    printf("Inserted: %d\n", data);
}

void deleteQueue()
{
    if (front == -1)
    {
        printf("Queue Underflow\n");
        return;
    }

    printf("Deleted: %d\n", q[front]);

    if (front == rear)
    {
        front = rear = -1;
    }
    else
    {
        front++;
    }
}

void displayQueue()
{
    if (front == -1)
    {
        printf("Queue is Empty\n");
        return;
    }

    printf("Queue Elements: ");

    for (int i = front; i <= rear; i++)
    {
        printf("%d ", q[i]);
    }

    printf("\n");
}

int main()
{
    int choice, data;

    do
    {
        printf("\n QUEUE MENU \n");
        printf("1. Insert\n");
        printf("2. Delete\n");
        printf("3. Display\n");
        printf("4. Exit\n");
        printf("Enter Choice: ");
        scanf("%d", &choice);

        switch (choice)
        {
            case 1:
                printf("Enter Data: ");
                scanf("%d", &data);
                inputQueue(data);
                break;

            case 2:
                deleteQueue();
                break;

            case 3:
                displayQueue();
                break;

            case 4:
                printf("Program Terminated\n");
                break;

            default:
                printf("Invalid Choice\n");
        }

    } while (choice != 4);

    return 0;
}
