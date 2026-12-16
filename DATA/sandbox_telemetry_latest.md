# sandbox_telemetry_parse — 2026-12-16 21:35:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4043955 lines=8807
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3943 |
| `process_role_sample` | 3943 |
| `store_fuse_start` | 911 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 3943} |
| `chromeGpuPssKb` | {'int': 3943} |
| `chromeOtherPssKb` | {'int': 3943} |
| `chromeProcesses` | {'int': 3943} |
| `chromeProfiles` | {'int': 3943} |
| `chromeRendererMaxPssKb` | {'int': 3943} |
| `chromeRendererPssKb` | {'int': 3943} |
| `chromeRenderers` | {'int': 3943} |
| `chromeTabs` | {'int': 3943} |
| `chromeTabsProbedProfiles` | {'int': 3943} |
| `chromeUtilityPssKb` | {'int': 3943} |
| `desktopPssKb` | {'int': 3943} |
| `hostPssKb` | {'int': 3943} |
| `kind` | {'str': 3943} |
| `memAvailableKb` | {'int': 3943} |
| `memTotalKb` | {'int': 3943} |
| `otherPssKb` | {'int': 3943} |
| `processes` | {'int': 3943} |
| `pssFallbackProcesses` | {'int': 3943} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3943} |
| `boundedLogPssKb` | {'int': 3943} |
| `boxNodeOtherPssKb` | {'int': 3943} |
| `cookiePersistPssKb` | {'int': 3943} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3943} |
| `execDaemonWindowProcesses` | {'int': 3943} |
| `execDaemonWindowPssKb` | {'int': 3943} |
| `kind` | {'str': 3943} |
| `playwrightServerPssKb` | {'int': 3943} |
| `playwrightWorkerPssKb` | {'int': 3943} |
| `sandHostPssKb` | {'int': 3943} |
| `sessionSyncPssKb` | {'int': 3943} |
| `supervisorPssKb` | {'int': 3943} |
| `uaGovernorPssKb` | {'int': 3943} |
| `unrecognizedNodeProcesses` | {'int': 3943} |
| `unrecognizedNodePssKb` | {'int': 3943} |
| `webBotAuthPssKb` | {'int': 3943} |
| `windowRouterPssKb` | {'int': 3943} |
| `xfcePanelPssKb` | {'int': 3943} |
| `xvfbPssKb` | {'int': 3943} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 911} |
| `kind` | {'str': 911} |
| `source` | {'str': 911} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3943 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
