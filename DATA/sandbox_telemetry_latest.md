# sandbox_telemetry_parse — 2026-12-16 19:23:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3943427 lines=8592
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3845 |
| `process_role_sample` | 3845 |
| `store_fuse_start` | 892 |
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
| `chromeBrowserPssKb` | {'int': 3845} |
| `chromeGpuPssKb` | {'int': 3845} |
| `chromeOtherPssKb` | {'int': 3845} |
| `chromeProcesses` | {'int': 3845} |
| `chromeProfiles` | {'int': 3845} |
| `chromeRendererMaxPssKb` | {'int': 3845} |
| `chromeRendererPssKb` | {'int': 3845} |
| `chromeRenderers` | {'int': 3845} |
| `chromeTabs` | {'int': 3845} |
| `chromeTabsProbedProfiles` | {'int': 3845} |
| `chromeUtilityPssKb` | {'int': 3845} |
| `desktopPssKb` | {'int': 3845} |
| `hostPssKb` | {'int': 3845} |
| `kind` | {'str': 3845} |
| `memAvailableKb` | {'int': 3845} |
| `memTotalKb` | {'int': 3845} |
| `otherPssKb` | {'int': 3845} |
| `processes` | {'int': 3845} |
| `pssFallbackProcesses` | {'int': 3845} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3845} |
| `boundedLogPssKb` | {'int': 3845} |
| `boxNodeOtherPssKb` | {'int': 3845} |
| `cookiePersistPssKb` | {'int': 3845} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3845} |
| `execDaemonWindowProcesses` | {'int': 3845} |
| `execDaemonWindowPssKb` | {'int': 3845} |
| `kind` | {'str': 3845} |
| `playwrightServerPssKb` | {'int': 3845} |
| `playwrightWorkerPssKb` | {'int': 3845} |
| `sandHostPssKb` | {'int': 3845} |
| `sessionSyncPssKb` | {'int': 3845} |
| `supervisorPssKb` | {'int': 3845} |
| `uaGovernorPssKb` | {'int': 3845} |
| `unrecognizedNodeProcesses` | {'int': 3845} |
| `unrecognizedNodePssKb` | {'int': 3845} |
| `webBotAuthPssKb` | {'int': 3845} |
| `windowRouterPssKb` | {'int': 3845} |
| `xfcePanelPssKb` | {'int': 3845} |
| `xvfbPssKb` | {'int': 3845} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 892} |
| `kind` | {'str': 892} |
| `source` | {'str': 892} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3845 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
