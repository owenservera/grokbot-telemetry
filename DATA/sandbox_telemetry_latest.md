# sandbox_telemetry_parse — 2026-12-16 03:10:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3224713 lines=7060
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3144 |
| `process_role_sample` | 3144 |
| `store_fuse_start` | 762 |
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
| `chromeBrowserPssKb` | {'int': 3144} |
| `chromeGpuPssKb` | {'int': 3144} |
| `chromeOtherPssKb` | {'int': 3144} |
| `chromeProcesses` | {'int': 3144} |
| `chromeProfiles` | {'int': 3144} |
| `chromeRendererMaxPssKb` | {'int': 3144} |
| `chromeRendererPssKb` | {'int': 3144} |
| `chromeRenderers` | {'int': 3144} |
| `chromeTabs` | {'int': 3144} |
| `chromeTabsProbedProfiles` | {'int': 3144} |
| `chromeUtilityPssKb` | {'int': 3144} |
| `desktopPssKb` | {'int': 3144} |
| `hostPssKb` | {'int': 3144} |
| `kind` | {'str': 3144} |
| `memAvailableKb` | {'int': 3144} |
| `memTotalKb` | {'int': 3144} |
| `otherPssKb` | {'int': 3144} |
| `processes` | {'int': 3144} |
| `pssFallbackProcesses` | {'int': 3144} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3144} |
| `boundedLogPssKb` | {'int': 3144} |
| `boxNodeOtherPssKb` | {'int': 3144} |
| `cookiePersistPssKb` | {'int': 3144} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3144} |
| `execDaemonWindowProcesses` | {'int': 3144} |
| `execDaemonWindowPssKb` | {'int': 3144} |
| `kind` | {'str': 3144} |
| `playwrightServerPssKb` | {'int': 3144} |
| `playwrightWorkerPssKb` | {'int': 3144} |
| `sandHostPssKb` | {'int': 3144} |
| `sessionSyncPssKb` | {'int': 3144} |
| `supervisorPssKb` | {'int': 3144} |
| `uaGovernorPssKb` | {'int': 3144} |
| `unrecognizedNodeProcesses` | {'int': 3144} |
| `unrecognizedNodePssKb` | {'int': 3144} |
| `webBotAuthPssKb` | {'int': 3144} |
| `windowRouterPssKb` | {'int': 3144} |
| `xfcePanelPssKb` | {'int': 3144} |
| `xvfbPssKb` | {'int': 3144} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 762} |
| `kind` | {'str': 762} |
| `source` | {'str': 762} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3144 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
