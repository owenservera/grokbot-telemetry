# sandbox_telemetry_parse — 2026-12-22 01:02:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7085514 lines=15364
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6914 |
| `process_role_sample` | 6914 |
| `store_fuse_start` | 1524 |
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
| `chromeBrowserPssKb` | {'int': 6914} |
| `chromeGpuPssKb` | {'int': 6914} |
| `chromeOtherPssKb` | {'int': 6914} |
| `chromeProcesses` | {'int': 6914} |
| `chromeProfiles` | {'int': 6914} |
| `chromeRendererMaxPssKb` | {'int': 6914} |
| `chromeRendererPssKb` | {'int': 6914} |
| `chromeRenderers` | {'int': 6914} |
| `chromeTabs` | {'int': 6914} |
| `chromeTabsProbedProfiles` | {'int': 6914} |
| `chromeUtilityPssKb` | {'int': 6914} |
| `desktopPssKb` | {'int': 6914} |
| `hostPssKb` | {'int': 6914} |
| `kind` | {'str': 6914} |
| `memAvailableKb` | {'int': 6914} |
| `memTotalKb` | {'int': 6914} |
| `otherPssKb` | {'int': 6914} |
| `processes` | {'int': 6914} |
| `pssFallbackProcesses` | {'int': 6914} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6914} |
| `boundedLogPssKb` | {'int': 6914} |
| `boxNodeOtherPssKb` | {'int': 6914} |
| `cookiePersistPssKb` | {'int': 6914} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6914} |
| `execDaemonWindowProcesses` | {'int': 6914} |
| `execDaemonWindowPssKb` | {'int': 6914} |
| `kind` | {'str': 6914} |
| `playwrightServerPssKb` | {'int': 6914} |
| `playwrightWorkerPssKb` | {'int': 6914} |
| `sandHostPssKb` | {'int': 6914} |
| `sessionSyncPssKb` | {'int': 6914} |
| `supervisorPssKb` | {'int': 6914} |
| `uaGovernorPssKb` | {'int': 6914} |
| `unrecognizedNodeProcesses` | {'int': 6914} |
| `unrecognizedNodePssKb` | {'int': 6914} |
| `webBotAuthPssKb` | {'int': 6914} |
| `windowRouterPssKb` | {'int': 6914} |
| `xfcePanelPssKb` | {'int': 6914} |
| `xvfbPssKb` | {'int': 6914} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1524} |
| `kind` | {'str': 1524} |
| `source` | {'str': 1524} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6914 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
