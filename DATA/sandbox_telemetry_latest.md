# sandbox_telemetry_parse — 2026-12-22 14:52:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7650080 lines=16594
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7464 |
| `process_role_sample` | 7464 |
| `store_fuse_start` | 1654 |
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
| `chromeBrowserPssKb` | {'int': 7464} |
| `chromeGpuPssKb` | {'int': 7464} |
| `chromeOtherPssKb` | {'int': 7464} |
| `chromeProcesses` | {'int': 7464} |
| `chromeProfiles` | {'int': 7464} |
| `chromeRendererMaxPssKb` | {'int': 7464} |
| `chromeRendererPssKb` | {'int': 7464} |
| `chromeRenderers` | {'int': 7464} |
| `chromeTabs` | {'int': 7464} |
| `chromeTabsProbedProfiles` | {'int': 7464} |
| `chromeUtilityPssKb` | {'int': 7464} |
| `desktopPssKb` | {'int': 7464} |
| `hostPssKb` | {'int': 7464} |
| `kind` | {'str': 7464} |
| `memAvailableKb` | {'int': 7464} |
| `memTotalKb` | {'int': 7464} |
| `otherPssKb` | {'int': 7464} |
| `processes` | {'int': 7464} |
| `pssFallbackProcesses` | {'int': 7464} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7464} |
| `boundedLogPssKb` | {'int': 7464} |
| `boxNodeOtherPssKb` | {'int': 7464} |
| `cookiePersistPssKb` | {'int': 7464} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7464} |
| `execDaemonWindowProcesses` | {'int': 7464} |
| `execDaemonWindowPssKb` | {'int': 7464} |
| `kind` | {'str': 7464} |
| `playwrightServerPssKb` | {'int': 7464} |
| `playwrightWorkerPssKb` | {'int': 7464} |
| `sandHostPssKb` | {'int': 7464} |
| `sessionSyncPssKb` | {'int': 7464} |
| `supervisorPssKb` | {'int': 7464} |
| `uaGovernorPssKb` | {'int': 7464} |
| `unrecognizedNodeProcesses` | {'int': 7464} |
| `unrecognizedNodePssKb` | {'int': 7464} |
| `webBotAuthPssKb` | {'int': 7464} |
| `windowRouterPssKb` | {'int': 7464} |
| `xfcePanelPssKb` | {'int': 7464} |
| `xvfbPssKb` | {'int': 7464} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1654} |
| `kind` | {'str': 1654} |
| `source` | {'str': 1654} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7464 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
