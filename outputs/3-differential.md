# 3-differential

_Model: qwen2.5:3b (local, via Ollama), temperature 0.3_

## Turn 1: prompt

```text
FICTIONAL training case for clinicians: 34-year-old with sudden severe headache ('worst ever'), neck stiffness, photophobia, onset 2 hours ago during exercise.
Give a differential diagnosis as a table: condition | supporting features | confidence (high/medium/low) | red flags | next step. Then list what must be ruled out first and why.
```

## Turn 1: response (53s)

| Condition | Supporting Features | Confidence (high/medium/low) | Red Flags | Next Step |
|-----------|---------------------|-------------------------------|------------|------------|
| Meningitis | High fever, stiff neck, photophobia, altered mental status | High | High fever, neck stiffness, altered mental status | Order a lumbar puncture and start empirical antibiotics. |
| Subarachnoid Hemorrhage (SAH) | Sudden severe headache (often described as the "worst headache of my life"), neck stiffness, photophobia, often described as a "thunderclap" headache | High | Sudden severe headache, neck stiffness, photophobia, often described as a "thunderclap" headache | Order a CT scan of the head with contrast and consider an urgent neurosurgical consultation if SAH is suspected. |
| Brain Tumor | Persistent headache, especially in the morning, changes in vision, seizures, focal neurological deficits | Medium | Persistent headache, changes in vision, seizures, focal neurological deficits | Order a MRI of the brain and consult a neuro-oncologist. |
| Temporal Lobe Epilepsy | Recurrent headaches, often described as "electrical" or "shooting" pain, aura, and focal neurological deficits | Medium | Recurrent headaches, often described as "electrical" or "shooting" pain, aura, and focal neurological deficits | Order an EEG and consult a neurologist. |
| Sinusitis | Facial pain, pressure, nasal congestion, runny nose, and headache | Low | Facial pain, pressure, nasal congestion, runny nose, and headache | Order a CT scan of the sinuses if symptoms are severe or worsening. |

**Red Flags:** 
- Sudden severe headache, especially if described as a "thunderclap" headache.
- Persistent or worsening headache, especially if accompanied by changes in vision, seizures, or focal neurological deficits.

**First must be ruled out:** 
- **Subarachnoid Hemorrhage (SAH)**: The "thunderclap" headache, neck stiffness, and photophobia are highly suggestive of SAH. Prompt imaging (CT scan with contrast) is crucial to identify any signs of bleeding, such as subdural or epidural hematomas, and to initiate appropriate treatment. If SAH is suspected, urgent neurosurgical consultation is necessary to consider procedures like aneurysm clipping or coiling, or surgical intervention to control bleeding. 

Educational use only, not medical advice.
