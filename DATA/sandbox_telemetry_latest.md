# sandbox_telemetry_parse — 2026-12-17 01:26:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4229401 lines=9201
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4124 |
| `process_role_sample` | 4124 |
| `store_fuse_start` | 943 |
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
| `chromeBrowserPssKb` | {'int': 4124} |
| `chromeGpuPssKb` | {'int': 4124} |
| `chromeOtherPssKb` | {'int': 4124} |
| `chromeProcesses` | {'int': 4124} |
| `chromeProfiles` | {'int': 4124} |
| `chromeRendererMaxPssKb` | {'int': 4124} |
| `chromeRendererPssKb` | {'int': 4124} |
| `chromeRenderers` | {'int': 4124} |
| `chromeTabs` | {'int': 4124} |
| `chromeTabsProbedProfiles` | {'int': 4124} |
| `chromeUtilityPssKb` | {'int': 4124} |
| `desktopPssKb` | {'int': 4124} |
| `hostPssKb` | {'int': 4124} |
| `kind` | {'str': 4124} |
| `memAvailableKb` | {'int': 4124} |
| `memTotalKb` | {'int': 4124} |
| `otherPssKb` | {'int': 4124} |
| `processes` | {'int': 4124} |
| `pssFallbackProcesses` | {'int': 4124} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4124} |
| `boundedLogPssKb` | {'int': 4124} |
| `boxNodeOtherPssKb` | {'int': 4124} |
| `cookiePersistPssKb` | {'int': 4124} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4124} |
| `execDaemonWindowProcesses` | {'int': 4124} |
| `execDaemonWindowPssKb` | {'int': 4124} |
| `kind` | {'str': 4124} |
| `playwrightServerPssKb` | {'int': 4124} |
| `playwrightWorkerPssKb` | {'int': 4124} |
| `sandHostPssKb` | {'int': 4124} |
| `sessionSyncPssKb` | {'int': 4124} |
| `supervisorPssKb` | {'int': 4124} |
| `uaGovernorPssKb` | {'int': 4124} |
| `unrecognizedNodeProcesses` | {'int': 4124} |
| `unrecognizedNodePssKb` | {'int': 4124} |
| `webBotAuthPssKb` | {'int': 4124} |
| `windowRouterPssKb` | {'int': 4124} |
| `xfcePanelPssKb` | {'int': 4124} |
| `xvfbPssKb` | {'int': 4124} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 943} |
| `kind` | {'str': 943} |
| `source` | {'str': 943} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4124 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
