# Accordion

The Accordion component is a user interface pattern that allows content to be collapsed and expanded. It is typically used to organize large amounts of content in a compact and user-friendly way, allowing users to reveal or hide sections as needed.

``` html
<wire:accordion.group>
    <wire:accordion>
        <h3>
            <wire:accordion.heading>What is this service/product for?</wire:accordion.heading>
        </h3>
        <wire:accordion.content>
            Our service is designed to help users simplify your experience, making it easier and more efficient to
            achieve your goals. Whether you're a beginner or an expert, our tools are built to be intuitive and
            effective.
        </wire:accordion.content>
    </wire:accordion>
    <wire:accordion>
        <h3>
            <wire:accordion.heading>How much does it cost?</wire:accordion.heading>
        </h3>
        <wire:accordion.content>
            We offer a range of pricing options to suit different needs. You can start with a free plan, and upgrade
            anytime to access premium features.
        </wire:accordion.content>
    </wire:accordion>
    <wire:accordion>
        <h3>
            <wire:accordion.heading>How do I get support if I need help?</wire:accordion.heading>
        </h3>
        <wire:accordion.content>
            You can contact our support team via the Contact Us page or by emailing support
            @example.com.
            We also offer a Help Center with guides and tutorials to assist you 24/7.
        </wire:accordion.content>
    </wire:accordion>
</wire:accordion.group>
```

## Transition

The Accordion component supports transitions for a smoother user experience.

```html
<wire:accordion.group transition>
    <wire:accordion>
        <h3>
            <wire:accordion.heading>What is this service/product for?</wire:accordion.heading>
        </h3>
        <wire:accordion.content>
            Our service is designed to help users simplify your experience, making it easier and more efficient to
            achieve your goals. Whether you're a beginner or an expert, our tools are built to be intuitive and
            effective.
        </wire:accordion.content>
    </wire:accordion>
    <wire:accordion>
        <h3>
            <wire:accordion.heading>How much does it cost?</wire:accordion.heading>
        </h3>
        <wire:accordion.content>
            We offer a range of pricing options to suit different needs. You can start with a free plan, and upgrade
            anytime to access premium features.
        </wire:accordion.content>
    </wire:accordion>
    <wire:accordion>
        <h3>
            <wire:accordion.heading>How do I get support if I need help?</wire:accordion.heading>
        </h3>
        <wire:accordion.content>
            You can contact our support team via the Contact Us page or by emailing support
            @example.com.
            We also offer a Help Center with guides and tutorials to assist you 24/7.
        </wire:accordion.content>
    </wire:accordion>
</wire:accordion.group>
```

## Exclusive

You can enforce the Accordion to only allow one item to be open at a time by using the prop `exclusive`

```html
<wire:accordion.group exclusive>
    <wire:accordion>
        <h3>
            <wire:accordion.heading>What is this service/product for?</wire:accordion.heading>
        </h3>
        <wire:accordion.content>
            Our service is designed to help users simplify your experience, making it easier and more efficient to
            achieve your goals. Whether you're a beginner or an expert, our tools are built to be intuitive and
            effective.
        </wire:accordion.content>
    </wire:accordion>
    <wire:accordion>
        <h3>
            <wire:accordion.heading>How much does it cost?</wire:accordion.heading>
        </h3>
        <wire:accordion.content>
            We offer a range of pricing options to suit different needs. You can start with a free plan, and upgrade
            anytime to access premium features.
        </wire:accordion.content>
    </wire:accordion>
    <wire:accordion>
        <h3>
            <wire:accordion.heading>How do I get support if I need help?</wire:accordion.heading>
        </h3>
        <wire:accordion.content>
            You can contact our support team via the Contact Us page or by emailing support
            @example.com.
            We also offer a Help Center with guides and tutorials to assist you 24/7.
        </wire:accordion.content>
    </wire:accordion>
</wire:accordion.group>
```

## Todo

Vertically stacked headers that expand/collapse associated content panels.
- [X] Header trigger is a <button>
- [X] aria-expanded reflects open/closed state
- [X] aria-controls points to the panel id
- [X] Panel has role='region' and aria-labelledby
- [ ] Arrow keys navigate between headers (optional)
- [ ] Escape closes open panel (optional)
- [X] Focus indicator is visible
                        