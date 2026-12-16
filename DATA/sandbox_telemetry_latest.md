# sandbox_telemetry_parse — 2026-12-16 07:51:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3423147 lines=7489
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3337 |
| `process_role_sample` | 3337 |
| `store_fuse_start` | 805 |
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
| `chromeBrowserPssKb` | {'int': 3337} |
| `chromeGpuPssKb` | {'int': 3337} |
| `chromeOtherPssKb` | {'int': 3337} |
| `chromeProcesses` | {'int': 3337} |
| `chromeProfiles` | {'int': 3337} |
| `chromeRendererMaxPssKb` | {'int': 3337} |
| `chromeRendererPssKb` | {'int': 3337} |
| `chromeRenderers` | {'int': 3337} |
| `chromeTabs` | {'int': 3337} |
| `chromeTabsProbedProfiles` | {'int': 3337} |
| `chromeUtilityPssKb` | {'int': 3337} |
| `desktopPssKb` | {'int': 3337} |
| `hostPssKb` | {'int': 3337} |
| `kind` | {'str': 3337} |
| `memAvailableKb` | {'int': 3337} |
| `memTotalKb` | {'int': 3337} |
| `otherPssKb` | {'int': 3337} |
| `processes` | {'int': 3337} |
| `pssFallbackProcesses` | {'int': 3337} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3337} |
| `boundedLogPssKb` | {'int': 3337} |
| `boxNodeOtherPssKb` | {'int': 3337} |
| `cookiePersistPssKb` | {'int': 3337} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3337} |
| `execDaemonWindowProcesses` | {'int': 3337} |
| `execDaemonWindowPssKb` | {'int': 3337} |
| `kind` | {'str': 3337} |
| `playwrightServerPssKb` | {'int': 3337} |
| `playwrightWorkerPssKb` | {'int': 3337} |
| `sandHostPssKb` | {'int': 3337} |
| `sessionSyncPssKb` | {'int': 3337} |
| `supervisorPssKb` | {'int': 3337} |
| `uaGovernorPssKb` | {'int': 3337} |
| `unrecognizedNodeProcesses` | {'int': 3337} |
| `unrecognizedNodePssKb` | {'int': 3337} |
| `webBotAuthPssKb` | {'int': 3337} |
| `windowRouterPssKb` | {'int': 3337} |
| `xfcePanelPssKb` | {'int': 3337} |
| `xvfbPssKb` | {'int': 3337} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 805} |
| `kind` | {'str': 805} |
| `source` | {'str': 805} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3337 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
