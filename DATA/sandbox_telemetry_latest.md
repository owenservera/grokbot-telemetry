# sandbox_telemetry_parse — 2026-12-17 13:51:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4805972 lines=10436
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4686 |
| `process_role_sample` | 4686 |
| `store_fuse_start` | 1054 |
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
| `chromeBrowserPssKb` | {'int': 4686} |
| `chromeGpuPssKb` | {'int': 4686} |
| `chromeOtherPssKb` | {'int': 4686} |
| `chromeProcesses` | {'int': 4686} |
| `chromeProfiles` | {'int': 4686} |
| `chromeRendererMaxPssKb` | {'int': 4686} |
| `chromeRendererPssKb` | {'int': 4686} |
| `chromeRenderers` | {'int': 4686} |
| `chromeTabs` | {'int': 4686} |
| `chromeTabsProbedProfiles` | {'int': 4686} |
| `chromeUtilityPssKb` | {'int': 4686} |
| `desktopPssKb` | {'int': 4686} |
| `hostPssKb` | {'int': 4686} |
| `kind` | {'str': 4686} |
| `memAvailableKb` | {'int': 4686} |
| `memTotalKb` | {'int': 4686} |
| `otherPssKb` | {'int': 4686} |
| `processes` | {'int': 4686} |
| `pssFallbackProcesses` | {'int': 4686} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4686} |
| `boundedLogPssKb` | {'int': 4686} |
| `boxNodeOtherPssKb` | {'int': 4686} |
| `cookiePersistPssKb` | {'int': 4686} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4686} |
| `execDaemonWindowProcesses` | {'int': 4686} |
| `execDaemonWindowPssKb` | {'int': 4686} |
| `kind` | {'str': 4686} |
| `playwrightServerPssKb` | {'int': 4686} |
| `playwrightWorkerPssKb` | {'int': 4686} |
| `sandHostPssKb` | {'int': 4686} |
| `sessionSyncPssKb` | {'int': 4686} |
| `supervisorPssKb` | {'int': 4686} |
| `uaGovernorPssKb` | {'int': 4686} |
| `unrecognizedNodeProcesses` | {'int': 4686} |
| `unrecognizedNodePssKb` | {'int': 4686} |
| `webBotAuthPssKb` | {'int': 4686} |
| `windowRouterPssKb` | {'int': 4686} |
| `xfcePanelPssKb` | {'int': 4686} |
| `xvfbPssKb` | {'int': 4686} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1054} |
| `kind` | {'str': 1054} |
| `source` | {'str': 1054} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4686 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
