# sandbox_telemetry_parse — 2026-12-16 12:37:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3626253 lines=7923
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3535 |
| `process_role_sample` | 3535 |
| `store_fuse_start` | 843 |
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
| `chromeBrowserPssKb` | {'int': 3535} |
| `chromeGpuPssKb` | {'int': 3535} |
| `chromeOtherPssKb` | {'int': 3535} |
| `chromeProcesses` | {'int': 3535} |
| `chromeProfiles` | {'int': 3535} |
| `chromeRendererMaxPssKb` | {'int': 3535} |
| `chromeRendererPssKb` | {'int': 3535} |
| `chromeRenderers` | {'int': 3535} |
| `chromeTabs` | {'int': 3535} |
| `chromeTabsProbedProfiles` | {'int': 3535} |
| `chromeUtilityPssKb` | {'int': 3535} |
| `desktopPssKb` | {'int': 3535} |
| `hostPssKb` | {'int': 3535} |
| `kind` | {'str': 3535} |
| `memAvailableKb` | {'int': 3535} |
| `memTotalKb` | {'int': 3535} |
| `otherPssKb` | {'int': 3535} |
| `processes` | {'int': 3535} |
| `pssFallbackProcesses` | {'int': 3535} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3535} |
| `boundedLogPssKb` | {'int': 3535} |
| `boxNodeOtherPssKb` | {'int': 3535} |
| `cookiePersistPssKb` | {'int': 3535} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3535} |
| `execDaemonWindowProcesses` | {'int': 3535} |
| `execDaemonWindowPssKb` | {'int': 3535} |
| `kind` | {'str': 3535} |
| `playwrightServerPssKb` | {'int': 3535} |
| `playwrightWorkerPssKb` | {'int': 3535} |
| `sandHostPssKb` | {'int': 3535} |
| `sessionSyncPssKb` | {'int': 3535} |
| `supervisorPssKb` | {'int': 3535} |
| `uaGovernorPssKb` | {'int': 3535} |
| `unrecognizedNodeProcesses` | {'int': 3535} |
| `unrecognizedNodePssKb` | {'int': 3535} |
| `webBotAuthPssKb` | {'int': 3535} |
| `windowRouterPssKb` | {'int': 3535} |
| `xfcePanelPssKb` | {'int': 3535} |
| `xvfbPssKb` | {'int': 3535} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 843} |
| `kind` | {'str': 843} |
| `source` | {'str': 843} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3535 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
