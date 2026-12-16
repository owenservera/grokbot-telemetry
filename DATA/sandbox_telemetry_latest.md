# sandbox_telemetry_parse — 2026-12-16 16:18:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3799245 lines=8289
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3704 |
| `process_role_sample` | 3704 |
| `store_fuse_start` | 871 |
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
| `chromeBrowserPssKb` | {'int': 3704} |
| `chromeGpuPssKb` | {'int': 3704} |
| `chromeOtherPssKb` | {'int': 3704} |
| `chromeProcesses` | {'int': 3704} |
| `chromeProfiles` | {'int': 3704} |
| `chromeRendererMaxPssKb` | {'int': 3704} |
| `chromeRendererPssKb` | {'int': 3704} |
| `chromeRenderers` | {'int': 3704} |
| `chromeTabs` | {'int': 3704} |
| `chromeTabsProbedProfiles` | {'int': 3704} |
| `chromeUtilityPssKb` | {'int': 3704} |
| `desktopPssKb` | {'int': 3704} |
| `hostPssKb` | {'int': 3704} |
| `kind` | {'str': 3704} |
| `memAvailableKb` | {'int': 3704} |
| `memTotalKb` | {'int': 3704} |
| `otherPssKb` | {'int': 3704} |
| `processes` | {'int': 3704} |
| `pssFallbackProcesses` | {'int': 3704} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3704} |
| `boundedLogPssKb` | {'int': 3704} |
| `boxNodeOtherPssKb` | {'int': 3704} |
| `cookiePersistPssKb` | {'int': 3704} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3704} |
| `execDaemonWindowProcesses` | {'int': 3704} |
| `execDaemonWindowPssKb` | {'int': 3704} |
| `kind` | {'str': 3704} |
| `playwrightServerPssKb` | {'int': 3704} |
| `playwrightWorkerPssKb` | {'int': 3704} |
| `sandHostPssKb` | {'int': 3704} |
| `sessionSyncPssKb` | {'int': 3704} |
| `supervisorPssKb` | {'int': 3704} |
| `uaGovernorPssKb` | {'int': 3704} |
| `unrecognizedNodeProcesses` | {'int': 3704} |
| `unrecognizedNodePssKb` | {'int': 3704} |
| `webBotAuthPssKb` | {'int': 3704} |
| `windowRouterPssKb` | {'int': 3704} |
| `xfcePanelPssKb` | {'int': 3704} |
| `xvfbPssKb` | {'int': 3704} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 871} |
| `kind` | {'str': 871} |
| `source` | {'str': 871} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3704 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
