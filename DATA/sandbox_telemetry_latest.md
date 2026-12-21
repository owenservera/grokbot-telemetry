# sandbox_telemetry_parse — 2026-12-21 19:43:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6851899 lines=14862
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6685 |
| `process_role_sample` | 6685 |
| `store_fuse_start` | 1480 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 6685} |
| `chromeGpuPssKb` | {'int': 6685} |
| `chromeOtherPssKb` | {'int': 6685} |
| `chromeProcesses` | {'int': 6685} |
| `chromeProfiles` | {'int': 6685} |
| `chromeRendererMaxPssKb` | {'int': 6685} |
| `chromeRendererPssKb` | {'int': 6685} |
| `chromeRenderers` | {'int': 6685} |
| `chromeTabs` | {'int': 6685} |
| `chromeTabsProbedProfiles` | {'int': 6685} |
| `chromeUtilityPssKb` | {'int': 6685} |
| `desktopPssKb` | {'int': 6685} |
| `hostPssKb` | {'int': 6685} |
| `kind` | {'str': 6685} |
| `memAvailableKb` | {'int': 6685} |
| `memTotalKb` | {'int': 6685} |
| `otherPssKb` | {'int': 6685} |
| `processes` | {'int': 6685} |
| `pssFallbackProcesses` | {'int': 6685} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6685} |
| `boundedLogPssKb` | {'int': 6685} |
| `boxNodeOtherPssKb` | {'int': 6685} |
| `cookiePersistPssKb` | {'int': 6685} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6685} |
| `execDaemonWindowProcesses` | {'int': 6685} |
| `execDaemonWindowPssKb` | {'int': 6685} |
| `kind` | {'str': 6685} |
| `playwrightServerPssKb` | {'int': 6685} |
| `playwrightWorkerPssKb` | {'int': 6685} |
| `sandHostPssKb` | {'int': 6685} |
| `sessionSyncPssKb` | {'int': 6685} |
| `supervisorPssKb` | {'int': 6685} |
| `uaGovernorPssKb` | {'int': 6685} |
| `unrecognizedNodeProcesses` | {'int': 6685} |
| `unrecognizedNodePssKb` | {'int': 6685} |
| `webBotAuthPssKb` | {'int': 6685} |
| `windowRouterPssKb` | {'int': 6685} |
| `xfcePanelPssKb` | {'int': 6685} |
| `xvfbPssKb` | {'int': 6685} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1480} |
| `kind` | {'str': 1480} |
| `source` | {'str': 1480} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6685 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
