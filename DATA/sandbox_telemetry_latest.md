# sandbox_telemetry_parse — 2026-12-16 14:14:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3700031 lines=8080
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3607 |
| `process_role_sample` | 3607 |
| `store_fuse_start` | 856 |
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
| `chromeBrowserPssKb` | {'int': 3607} |
| `chromeGpuPssKb` | {'int': 3607} |
| `chromeOtherPssKb` | {'int': 3607} |
| `chromeProcesses` | {'int': 3607} |
| `chromeProfiles` | {'int': 3607} |
| `chromeRendererMaxPssKb` | {'int': 3607} |
| `chromeRendererPssKb` | {'int': 3607} |
| `chromeRenderers` | {'int': 3607} |
| `chromeTabs` | {'int': 3607} |
| `chromeTabsProbedProfiles` | {'int': 3607} |
| `chromeUtilityPssKb` | {'int': 3607} |
| `desktopPssKb` | {'int': 3607} |
| `hostPssKb` | {'int': 3607} |
| `kind` | {'str': 3607} |
| `memAvailableKb` | {'int': 3607} |
| `memTotalKb` | {'int': 3607} |
| `otherPssKb` | {'int': 3607} |
| `processes` | {'int': 3607} |
| `pssFallbackProcesses` | {'int': 3607} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3607} |
| `boundedLogPssKb` | {'int': 3607} |
| `boxNodeOtherPssKb` | {'int': 3607} |
| `cookiePersistPssKb` | {'int': 3607} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3607} |
| `execDaemonWindowProcesses` | {'int': 3607} |
| `execDaemonWindowPssKb` | {'int': 3607} |
| `kind` | {'str': 3607} |
| `playwrightServerPssKb` | {'int': 3607} |
| `playwrightWorkerPssKb` | {'int': 3607} |
| `sandHostPssKb` | {'int': 3607} |
| `sessionSyncPssKb` | {'int': 3607} |
| `supervisorPssKb` | {'int': 3607} |
| `uaGovernorPssKb` | {'int': 3607} |
| `unrecognizedNodeProcesses` | {'int': 3607} |
| `unrecognizedNodePssKb` | {'int': 3607} |
| `webBotAuthPssKb` | {'int': 3607} |
| `windowRouterPssKb` | {'int': 3607} |
| `xfcePanelPssKb` | {'int': 3607} |
| `xvfbPssKb` | {'int': 3607} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 856} |
| `kind` | {'str': 856} |
| `source` | {'str': 856} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3607 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
