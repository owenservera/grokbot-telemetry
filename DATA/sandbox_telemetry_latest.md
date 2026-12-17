# sandbox_telemetry_parse — 2026-12-17 14:20:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4824541 lines=10477
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4704 |
| `process_role_sample` | 4704 |
| `store_fuse_start` | 1059 |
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
| `chromeBrowserPssKb` | {'int': 4704} |
| `chromeGpuPssKb` | {'int': 4704} |
| `chromeOtherPssKb` | {'int': 4704} |
| `chromeProcesses` | {'int': 4704} |
| `chromeProfiles` | {'int': 4704} |
| `chromeRendererMaxPssKb` | {'int': 4704} |
| `chromeRendererPssKb` | {'int': 4704} |
| `chromeRenderers` | {'int': 4704} |
| `chromeTabs` | {'int': 4704} |
| `chromeTabsProbedProfiles` | {'int': 4704} |
| `chromeUtilityPssKb` | {'int': 4704} |
| `desktopPssKb` | {'int': 4704} |
| `hostPssKb` | {'int': 4704} |
| `kind` | {'str': 4704} |
| `memAvailableKb` | {'int': 4704} |
| `memTotalKb` | {'int': 4704} |
| `otherPssKb` | {'int': 4704} |
| `processes` | {'int': 4704} |
| `pssFallbackProcesses` | {'int': 4704} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4704} |
| `boundedLogPssKb` | {'int': 4704} |
| `boxNodeOtherPssKb` | {'int': 4704} |
| `cookiePersistPssKb` | {'int': 4704} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4704} |
| `execDaemonWindowProcesses` | {'int': 4704} |
| `execDaemonWindowPssKb` | {'int': 4704} |
| `kind` | {'str': 4704} |
| `playwrightServerPssKb` | {'int': 4704} |
| `playwrightWorkerPssKb` | {'int': 4704} |
| `sandHostPssKb` | {'int': 4704} |
| `sessionSyncPssKb` | {'int': 4704} |
| `supervisorPssKb` | {'int': 4704} |
| `uaGovernorPssKb` | {'int': 4704} |
| `unrecognizedNodeProcesses` | {'int': 4704} |
| `unrecognizedNodePssKb` | {'int': 4704} |
| `webBotAuthPssKb` | {'int': 4704} |
| `windowRouterPssKb` | {'int': 4704} |
| `xfcePanelPssKb` | {'int': 4704} |
| `xvfbPssKb` | {'int': 4704} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1059} |
| `kind` | {'str': 1059} |
| `source` | {'str': 1059} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4704 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
