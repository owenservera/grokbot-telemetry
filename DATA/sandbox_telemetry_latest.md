# sandbox_telemetry_parse — 2026-12-17 00:32:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4182417 lines=9103
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4078 |
| `process_role_sample` | 4078 |
| `store_fuse_start` | 937 |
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
| `chromeBrowserPssKb` | {'int': 4078} |
| `chromeGpuPssKb` | {'int': 4078} |
| `chromeOtherPssKb` | {'int': 4078} |
| `chromeProcesses` | {'int': 4078} |
| `chromeProfiles` | {'int': 4078} |
| `chromeRendererMaxPssKb` | {'int': 4078} |
| `chromeRendererPssKb` | {'int': 4078} |
| `chromeRenderers` | {'int': 4078} |
| `chromeTabs` | {'int': 4078} |
| `chromeTabsProbedProfiles` | {'int': 4078} |
| `chromeUtilityPssKb` | {'int': 4078} |
| `desktopPssKb` | {'int': 4078} |
| `hostPssKb` | {'int': 4078} |
| `kind` | {'str': 4078} |
| `memAvailableKb` | {'int': 4078} |
| `memTotalKb` | {'int': 4078} |
| `otherPssKb` | {'int': 4078} |
| `processes` | {'int': 4078} |
| `pssFallbackProcesses` | {'int': 4078} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4078} |
| `boundedLogPssKb` | {'int': 4078} |
| `boxNodeOtherPssKb` | {'int': 4078} |
| `cookiePersistPssKb` | {'int': 4078} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4078} |
| `execDaemonWindowProcesses` | {'int': 4078} |
| `execDaemonWindowPssKb` | {'int': 4078} |
| `kind` | {'str': 4078} |
| `playwrightServerPssKb` | {'int': 4078} |
| `playwrightWorkerPssKb` | {'int': 4078} |
| `sandHostPssKb` | {'int': 4078} |
| `sessionSyncPssKb` | {'int': 4078} |
| `supervisorPssKb` | {'int': 4078} |
| `uaGovernorPssKb` | {'int': 4078} |
| `unrecognizedNodeProcesses` | {'int': 4078} |
| `unrecognizedNodePssKb` | {'int': 4078} |
| `webBotAuthPssKb` | {'int': 4078} |
| `windowRouterPssKb` | {'int': 4078} |
| `xfcePanelPssKb` | {'int': 4078} |
| `xvfbPssKb` | {'int': 4078} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 937} |
| `kind` | {'str': 937} |
| `source` | {'str': 937} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4078 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
