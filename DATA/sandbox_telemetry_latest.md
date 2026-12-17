# sandbox_telemetry_parse — 2026-12-17 13:30:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4790509 lines=10402
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4671 |
| `process_role_sample` | 4671 |
| `store_fuse_start` | 1050 |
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
| `chromeBrowserPssKb` | {'int': 4671} |
| `chromeGpuPssKb` | {'int': 4671} |
| `chromeOtherPssKb` | {'int': 4671} |
| `chromeProcesses` | {'int': 4671} |
| `chromeProfiles` | {'int': 4671} |
| `chromeRendererMaxPssKb` | {'int': 4671} |
| `chromeRendererPssKb` | {'int': 4671} |
| `chromeRenderers` | {'int': 4671} |
| `chromeTabs` | {'int': 4671} |
| `chromeTabsProbedProfiles` | {'int': 4671} |
| `chromeUtilityPssKb` | {'int': 4671} |
| `desktopPssKb` | {'int': 4671} |
| `hostPssKb` | {'int': 4671} |
| `kind` | {'str': 4671} |
| `memAvailableKb` | {'int': 4671} |
| `memTotalKb` | {'int': 4671} |
| `otherPssKb` | {'int': 4671} |
| `processes` | {'int': 4671} |
| `pssFallbackProcesses` | {'int': 4671} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4671} |
| `boundedLogPssKb` | {'int': 4671} |
| `boxNodeOtherPssKb` | {'int': 4671} |
| `cookiePersistPssKb` | {'int': 4671} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4671} |
| `execDaemonWindowProcesses` | {'int': 4671} |
| `execDaemonWindowPssKb` | {'int': 4671} |
| `kind` | {'str': 4671} |
| `playwrightServerPssKb` | {'int': 4671} |
| `playwrightWorkerPssKb` | {'int': 4671} |
| `sandHostPssKb` | {'int': 4671} |
| `sessionSyncPssKb` | {'int': 4671} |
| `supervisorPssKb` | {'int': 4671} |
| `uaGovernorPssKb` | {'int': 4671} |
| `unrecognizedNodeProcesses` | {'int': 4671} |
| `unrecognizedNodePssKb` | {'int': 4671} |
| `webBotAuthPssKb` | {'int': 4671} |
| `windowRouterPssKb` | {'int': 4671} |
| `xfcePanelPssKb` | {'int': 4671} |
| `xvfbPssKb` | {'int': 4671} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1050} |
| `kind` | {'str': 1050} |
| `source` | {'str': 1050} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4671 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
