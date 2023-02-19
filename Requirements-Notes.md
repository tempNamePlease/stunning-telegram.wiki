# General Requirement Statement Notes

## Product and Process Requirements

A product requirement is a need placed on the software that is being developed.
A process requirement is a constraint on how the development of the software needs to happen.

## Functional and Nonfunctional Requirements

Functional requirements describe the functions that the software has to do like a feature.
Nonfunctional requirements are the ones that act to constrain the product in ways that aren't features. They dictate maintainability, safety, reliability, security, interoperability.

## Requirements Construct

A requirement should be to solve a problem, be measurable, bound by constraints, be made with the stakeholder in mind not the user, and be verifiable. Conditions placed on the requirements are measurable and not subject to interpretation but not heavy handed. "It is important to transform the stakeholder needs into stakeholder requirements without imposing unnecessary bounds on the solution space." (29148-2018 5.2.4).

![image](https://user-images.githubusercontent.com/71856126/219959821-807d6106-e8b3-431a-b0e8-651bd2ab6508.png)

## Characteristics of individual requirements

All good requirements have these qualifications:

Necessary - defines an essential need

Appropriate - allows for implementation independence ", including design solutions in the requirements creates the risk that potential design solutions could be overlooked or eliminated" (29148-2018 5.2.5)

Unambiguous - cannot be misinterpreted 

Complete - doesn't leave information left out 

Singular - only touches on one capability

Feasible - can be done with an acceptable level of risk

Verifiable - can be proven to the customer's satisfaction

Correct - is accurate

Conforming - follow an approved standard template 

## Requirements language criteria

"Requirements should state 'what' is needed, not 'how'."(29148-2018 5.2.7) We must define these requirements to let others work within clear boundaries. As such we do not use superlatives, subjective language, vague pronouns, ambiguous terms, ambiguous logical statements, open-ended, non-verifiable terms, comparative phrases, loopholes, terms that imply totality, incomplete references.

## Requirements attributes

To make requirements analysis easier we should include descriptive attributes to assist in finding other relevant requirements to better mange them ass a whole. 

**examples of requirements attributes:**

Identification

Version Number

Owner

Stakeholder Priority

Risk

Rationale

Difficulty

Type

**examples of the requirements type attribute:**

Functional/Performance

Interface

Process Requirements

Quality (Non-Functional) Requirements

Usability/Quality-in-Use Requirements

Human Factors Requirements


# Sample Requirement Statement

When the alarm signal is received the system shall beep through it's speakers until it receives a stopping signal. 

## Characteristics of this individual requirement

Necessary - a clock needs to make noise to wake you until you are awake enough to shut it off.

Appropriate - The requirement doesn't not go into how these signals are received or sent just that they need to operate based on these states.

Unambiguous - There's no verbiage that's unbounded.

Complete - This covers all there is to sounding an alarm.

Singular - only covers what there is to sounding an alarm, not how to set or how to make buttons.

Feasible - It's an alarm clock, there's not much risk.

Verifiable - I can show this to a customer

Correct - the requirement is true

Conforming - The requirement does follow an approved standard template from 29148-2018 5.2.4 Figure 1

## Requirements language criteria

alarm-1; Priority: Medium; When the alarm signal is received the system shall beep through it's speakers until it receives a stopping signal. 

## Requirements attributes

**Identification**
alarm-1; When the alarm signal is received the system shall beep through it's speakers until it receives a stopping signal.
**Stakeholder Priority**
alarm-1; Priority: Medium; When the alarm signal is received the system shall beep through it's speakers until it receives a stopping signal. 
**Type**
product requirement. This is defining what is needed from the software. There is nothing In this requirement that defines how the product should be made.