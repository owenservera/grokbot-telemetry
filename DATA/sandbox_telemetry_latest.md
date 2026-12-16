# sandbox_telemetry_parse — 2026-12-16 20:36:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3998788 lines=8710
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3899 |
| `process_role_sample` | 3899 |
| `store_fuse_start` | 902 |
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
| `chromeBrowserPssKb` | {'int': 3899} |
| `chromeGpuPssKb` | {'int': 3899} |
| `chromeOtherPssKb` | {'int': 3899} |
| `chromeProcesses` | {'int': 3899} |
| `chromeProfiles` | {'int': 3899} |
| `chromeRendererMaxPssKb` | {'int': 3899} |
| `chromeRendererPssKb` | {'int': 3899} |
| `chromeRenderers` | {'int': 3899} |
| `chromeTabs` | {'int': 3899} |
| `chromeTabsProbedProfiles` | {'int': 3899} |
| `chromeUtilityPssKb` | {'int': 3899} |
| `desktopPssKb` | {'int': 3899} |
| `hostPssKb` | {'int': 3899} |
| `kind` | {'str': 3899} |
| `memAvailableKb` | {'int': 3899} |
| `memTotalKb` | {'int': 3899} |
| `otherPssKb` | {'int': 3899} |
| `processes` | {'int': 3899} |
| `pssFallbackProcesses` | {'int': 3899} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3899} |
| `boundedLogPssKb` | {'int': 3899} |
| `boxNodeOtherPssKb` | {'int': 3899} |
| `cookiePersistPssKb` | {'int': 3899} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3899} |
| `execDaemonWindowProcesses` | {'int': 3899} |
| `execDaemonWindowPssKb` | {'int': 3899} |
| `kind` | {'str': 3899} |
| `playwrightServerPssKb` | {'int': 3899} |
| `playwrightWorkerPssKb` | {'int': 3899} |
| `sandHostPssKb` | {'int': 3899} |
| `sessionSyncPssKb` | {'int': 3899} |
| `supervisorPssKb` | {'int': 3899} |
| `uaGovernorPssKb` | {'int': 3899} |
| `unrecognizedNodeProcesses` | {'int': 3899} |
| `unrecognizedNodePssKb` | {'int': 3899} |
| `webBotAuthPssKb` | {'int': 3899} |
| `windowRouterPssKb` | {'int': 3899} |
| `xfcePanelPssKb` | {'int': 3899} |
| `xvfbPssKb` | {'int': 3899} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 902} |
| `kind` | {'str': 902} |
| `source` | {'str': 902} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3899 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
