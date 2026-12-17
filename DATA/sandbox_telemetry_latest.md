# sandbox_telemetry_parse — 2026-12-17 07:33:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4505827 lines=9798
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4393 |
| `process_role_sample` | 4393 |
| `store_fuse_start` | 1002 |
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
| `chromeBrowserPssKb` | {'int': 4393} |
| `chromeGpuPssKb` | {'int': 4393} |
| `chromeOtherPssKb` | {'int': 4393} |
| `chromeProcesses` | {'int': 4393} |
| `chromeProfiles` | {'int': 4393} |
| `chromeRendererMaxPssKb` | {'int': 4393} |
| `chromeRendererPssKb` | {'int': 4393} |
| `chromeRenderers` | {'int': 4393} |
| `chromeTabs` | {'int': 4393} |
| `chromeTabsProbedProfiles` | {'int': 4393} |
| `chromeUtilityPssKb` | {'int': 4393} |
| `desktopPssKb` | {'int': 4393} |
| `hostPssKb` | {'int': 4393} |
| `kind` | {'str': 4393} |
| `memAvailableKb` | {'int': 4393} |
| `memTotalKb` | {'int': 4393} |
| `otherPssKb` | {'int': 4393} |
| `processes` | {'int': 4393} |
| `pssFallbackProcesses` | {'int': 4393} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4393} |
| `boundedLogPssKb` | {'int': 4393} |
| `boxNodeOtherPssKb` | {'int': 4393} |
| `cookiePersistPssKb` | {'int': 4393} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4393} |
| `execDaemonWindowProcesses` | {'int': 4393} |
| `execDaemonWindowPssKb` | {'int': 4393} |
| `kind` | {'str': 4393} |
| `playwrightServerPssKb` | {'int': 4393} |
| `playwrightWorkerPssKb` | {'int': 4393} |
| `sandHostPssKb` | {'int': 4393} |
| `sessionSyncPssKb` | {'int': 4393} |
| `supervisorPssKb` | {'int': 4393} |
| `uaGovernorPssKb` | {'int': 4393} |
| `unrecognizedNodeProcesses` | {'int': 4393} |
| `unrecognizedNodePssKb` | {'int': 4393} |
| `webBotAuthPssKb` | {'int': 4393} |
| `windowRouterPssKb` | {'int': 4393} |
| `xfcePanelPssKb` | {'int': 4393} |
| `xvfbPssKb` | {'int': 4393} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1002} |
| `kind` | {'str': 1002} |
| `source` | {'str': 1002} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4393 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
