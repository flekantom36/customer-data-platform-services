# Customer Data Platform Services

This project implements a comprehensive customer identity resolution system on the blockchain. The smart contract enables CDP providers to unify customer profiles, resolve identities across touchpoints, and manage data segmentation with proper consent handling.

## How It Works

Customer data platforms need to solve the identity resolution problem - connecting fragmented customer interactions into unified profiles. This contract handles that core challenge by maintaining customer profiles with linked identities, enabling data unification while preserving privacy controls.

## Core Features

- **Identity Resolution**: Create unified customer profiles and link multiple email identities
- **Profile Unification**: Merge customer data from different sources into single profiles  
- **Segmentation Engine**: Create behavioral segments and assign customers based on scoring criteria
- **Data Activation**: Set channel preferences and consent status for marketing activation
- **Privacy Controls**: Track consent status and data usage permissions per profile

## Technical Notes

Implements efficient identity linking using Clarity maps - IdentityLinks provides O(1) email-to-profile lookups while CustomerProfiles stores the unified data. The segmentation system uses composite keys for flexible profile-segment relationships.

Built with scalability in mind since CDP systems handle millions of profiles. The contract separates identity linking from profile data, making it easier to add new identity sources without restructuring existing profiles.
