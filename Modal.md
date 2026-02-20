# Modal
An overlay window requiring user interaction before returning to main content.

```html
<wire:modal.trigger name="modal-1">Open</wire:modal.trigger>
<wire:modal name="modal-1">
    <wire:heading size="lg">My modal</wire:heading>
    <wire:text class="mb-2">
        This is a basic alert dialog. You can use the wire:dialog component to display important messages or
        confirmations to users in a modal format.
    </wire:text>
</wire:modal>
```
