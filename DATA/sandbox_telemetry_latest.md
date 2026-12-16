# sandbox_telemetry_parse — 2026-12-16 16:13:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3794190 lines=8279
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3699 |
| `process_role_sample` | 3699 |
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
| `chromeBrowserPssKb` | {'int': 3699} |
| `chromeGpuPssKb` | {'int': 3699} |
| `chromeOtherPssKb` | {'int': 3699} |
| `chromeProcesses` | {'int': 3699} |
| `chromeProfiles` | {'int': 3699} |
| `chromeRendererMaxPssKb` | {'int': 3699} |
| `chromeRendererPssKb` | {'int': 3699} |
| `chromeRenderers` | {'int': 3699} |
| `chromeTabs` | {'int': 3699} |
| `chromeTabsProbedProfiles` | {'int': 3699} |
| `chromeUtilityPssKb` | {'int': 3699} |
| `desktopPssKb` | {'int': 3699} |
| `hostPssKb` | {'int': 3699} |
| `kind` | {'str': 3699} |
| `memAvailableKb` | {'int': 3699} |
| `memTotalKb` | {'int': 3699} |
| `otherPssKb` | {'int': 3699} |
| `processes` | {'int': 3699} |
| `pssFallbackProcesses` | {'int': 3699} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3699} |
| `boundedLogPssKb` | {'int': 3699} |
| `boxNodeOtherPssKb` | {'int': 3699} |
| `cookiePersistPssKb` | {'int': 3699} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3699} |
| `execDaemonWindowProcesses` | {'int': 3699} |
| `execDaemonWindowPssKb` | {'int': 3699} |
| `kind` | {'str': 3699} |
| `playwrightServerPssKb` | {'int': 3699} |
| `playwrightWorkerPssKb` | {'int': 3699} |
| `sandHostPssKb` | {'int': 3699} |
| `sessionSyncPssKb` | {'int': 3699} |
| `supervisorPssKb` | {'int': 3699} |
| `uaGovernorPssKb` | {'int': 3699} |
| `unrecognizedNodeProcesses` | {'int': 3699} |
| `unrecognizedNodePssKb` | {'int': 3699} |
| `webBotAuthPssKb` | {'int': 3699} |
| `windowRouterPssKb` | {'int': 3699} |
| `xfcePanelPssKb` | {'int': 3699} |
| `xvfbPssKb` | {'int': 3699} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 871} |
| `kind` | {'str': 871} |
| `source` | {'str': 871} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3699 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
