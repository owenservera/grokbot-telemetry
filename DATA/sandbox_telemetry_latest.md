# sandbox_telemetry_parse — 2026-12-17 06:07:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4439057 lines=9654
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4328 |
| `process_role_sample` | 4328 |
| `store_fuse_start` | 988 |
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
| `chromeBrowserPssKb` | {'int': 4328} |
| `chromeGpuPssKb` | {'int': 4328} |
| `chromeOtherPssKb` | {'int': 4328} |
| `chromeProcesses` | {'int': 4328} |
| `chromeProfiles` | {'int': 4328} |
| `chromeRendererMaxPssKb` | {'int': 4328} |
| `chromeRendererPssKb` | {'int': 4328} |
| `chromeRenderers` | {'int': 4328} |
| `chromeTabs` | {'int': 4328} |
| `chromeTabsProbedProfiles` | {'int': 4328} |
| `chromeUtilityPssKb` | {'int': 4328} |
| `desktopPssKb` | {'int': 4328} |
| `hostPssKb` | {'int': 4328} |
| `kind` | {'str': 4328} |
| `memAvailableKb` | {'int': 4328} |
| `memTotalKb` | {'int': 4328} |
| `otherPssKb` | {'int': 4328} |
| `processes` | {'int': 4328} |
| `pssFallbackProcesses` | {'int': 4328} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4328} |
| `boundedLogPssKb` | {'int': 4328} |
| `boxNodeOtherPssKb` | {'int': 4328} |
| `cookiePersistPssKb` | {'int': 4328} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4328} |
| `execDaemonWindowProcesses` | {'int': 4328} |
| `execDaemonWindowPssKb` | {'int': 4328} |
| `kind` | {'str': 4328} |
| `playwrightServerPssKb` | {'int': 4328} |
| `playwrightWorkerPssKb` | {'int': 4328} |
| `sandHostPssKb` | {'int': 4328} |
| `sessionSyncPssKb` | {'int': 4328} |
| `supervisorPssKb` | {'int': 4328} |
| `uaGovernorPssKb` | {'int': 4328} |
| `unrecognizedNodeProcesses` | {'int': 4328} |
| `unrecognizedNodePssKb` | {'int': 4328} |
| `webBotAuthPssKb` | {'int': 4328} |
| `windowRouterPssKb` | {'int': 4328} |
| `xfcePanelPssKb` | {'int': 4328} |
| `xvfbPssKb` | {'int': 4328} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 988} |
| `kind` | {'str': 988} |
| `source` | {'str': 988} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4328 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
