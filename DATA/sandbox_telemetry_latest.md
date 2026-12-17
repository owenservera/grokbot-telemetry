# sandbox_telemetry_parse — 2026-12-17 09:21:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4593902 lines=9985
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4479 |
| `process_role_sample` | 4479 |
| `store_fuse_start` | 1017 |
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
| `chromeBrowserPssKb` | {'int': 4479} |
| `chromeGpuPssKb` | {'int': 4479} |
| `chromeOtherPssKb` | {'int': 4479} |
| `chromeProcesses` | {'int': 4479} |
| `chromeProfiles` | {'int': 4479} |
| `chromeRendererMaxPssKb` | {'int': 4479} |
| `chromeRendererPssKb` | {'int': 4479} |
| `chromeRenderers` | {'int': 4479} |
| `chromeTabs` | {'int': 4479} |
| `chromeTabsProbedProfiles` | {'int': 4479} |
| `chromeUtilityPssKb` | {'int': 4479} |
| `desktopPssKb` | {'int': 4479} |
| `hostPssKb` | {'int': 4479} |
| `kind` | {'str': 4479} |
| `memAvailableKb` | {'int': 4479} |
| `memTotalKb` | {'int': 4479} |
| `otherPssKb` | {'int': 4479} |
| `processes` | {'int': 4479} |
| `pssFallbackProcesses` | {'int': 4479} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4479} |
| `boundedLogPssKb` | {'int': 4479} |
| `boxNodeOtherPssKb` | {'int': 4479} |
| `cookiePersistPssKb` | {'int': 4479} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4479} |
| `execDaemonWindowProcesses` | {'int': 4479} |
| `execDaemonWindowPssKb` | {'int': 4479} |
| `kind` | {'str': 4479} |
| `playwrightServerPssKb` | {'int': 4479} |
| `playwrightWorkerPssKb` | {'int': 4479} |
| `sandHostPssKb` | {'int': 4479} |
| `sessionSyncPssKb` | {'int': 4479} |
| `supervisorPssKb` | {'int': 4479} |
| `uaGovernorPssKb` | {'int': 4479} |
| `unrecognizedNodeProcesses` | {'int': 4479} |
| `unrecognizedNodePssKb` | {'int': 4479} |
| `webBotAuthPssKb` | {'int': 4479} |
| `windowRouterPssKb` | {'int': 4479} |
| `xfcePanelPssKb` | {'int': 4479} |
| `xvfbPssKb` | {'int': 4479} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1017} |
| `kind` | {'str': 1017} |
| `source` | {'str': 1017} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4479 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
