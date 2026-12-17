# sandbox_telemetry_parse — 2026-12-17 02:22:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4269505 lines=9288
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4163 |
| `process_role_sample` | 4163 |
| `store_fuse_start` | 952 |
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
| `chromeBrowserPssKb` | {'int': 4163} |
| `chromeGpuPssKb` | {'int': 4163} |
| `chromeOtherPssKb` | {'int': 4163} |
| `chromeProcesses` | {'int': 4163} |
| `chromeProfiles` | {'int': 4163} |
| `chromeRendererMaxPssKb` | {'int': 4163} |
| `chromeRendererPssKb` | {'int': 4163} |
| `chromeRenderers` | {'int': 4163} |
| `chromeTabs` | {'int': 4163} |
| `chromeTabsProbedProfiles` | {'int': 4163} |
| `chromeUtilityPssKb` | {'int': 4163} |
| `desktopPssKb` | {'int': 4163} |
| `hostPssKb` | {'int': 4163} |
| `kind` | {'str': 4163} |
| `memAvailableKb` | {'int': 4163} |
| `memTotalKb` | {'int': 4163} |
| `otherPssKb` | {'int': 4163} |
| `processes` | {'int': 4163} |
| `pssFallbackProcesses` | {'int': 4163} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4163} |
| `boundedLogPssKb` | {'int': 4163} |
| `boxNodeOtherPssKb` | {'int': 4163} |
| `cookiePersistPssKb` | {'int': 4163} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4163} |
| `execDaemonWindowProcesses` | {'int': 4163} |
| `execDaemonWindowPssKb` | {'int': 4163} |
| `kind` | {'str': 4163} |
| `playwrightServerPssKb` | {'int': 4163} |
| `playwrightWorkerPssKb` | {'int': 4163} |
| `sandHostPssKb` | {'int': 4163} |
| `sessionSyncPssKb` | {'int': 4163} |
| `supervisorPssKb` | {'int': 4163} |
| `uaGovernorPssKb` | {'int': 4163} |
| `unrecognizedNodeProcesses` | {'int': 4163} |
| `unrecognizedNodePssKb` | {'int': 4163} |
| `webBotAuthPssKb` | {'int': 4163} |
| `windowRouterPssKb` | {'int': 4163} |
| `xfcePanelPssKb` | {'int': 4163} |
| `xvfbPssKb` | {'int': 4163} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 952} |
| `kind` | {'str': 952} |
| `source` | {'str': 952} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4163 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
