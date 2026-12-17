# sandbox_telemetry_parse — 2026-12-17 22:46:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5195538 lines=11280
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5065 |
| `process_role_sample` | 5065 |
| `store_fuse_start` | 1140 |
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
| `chromeBrowserPssKb` | {'int': 5065} |
| `chromeGpuPssKb` | {'int': 5065} |
| `chromeOtherPssKb` | {'int': 5065} |
| `chromeProcesses` | {'int': 5065} |
| `chromeProfiles` | {'int': 5065} |
| `chromeRendererMaxPssKb` | {'int': 5065} |
| `chromeRendererPssKb` | {'int': 5065} |
| `chromeRenderers` | {'int': 5065} |
| `chromeTabs` | {'int': 5065} |
| `chromeTabsProbedProfiles` | {'int': 5065} |
| `chromeUtilityPssKb` | {'int': 5065} |
| `desktopPssKb` | {'int': 5065} |
| `hostPssKb` | {'int': 5065} |
| `kind` | {'str': 5065} |
| `memAvailableKb` | {'int': 5065} |
| `memTotalKb` | {'int': 5065} |
| `otherPssKb` | {'int': 5065} |
| `processes` | {'int': 5065} |
| `pssFallbackProcesses` | {'int': 5065} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5065} |
| `boundedLogPssKb` | {'int': 5065} |
| `boxNodeOtherPssKb` | {'int': 5065} |
| `cookiePersistPssKb` | {'int': 5065} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5065} |
| `execDaemonWindowProcesses` | {'int': 5065} |
| `execDaemonWindowPssKb` | {'int': 5065} |
| `kind` | {'str': 5065} |
| `playwrightServerPssKb` | {'int': 5065} |
| `playwrightWorkerPssKb` | {'int': 5065} |
| `sandHostPssKb` | {'int': 5065} |
| `sessionSyncPssKb` | {'int': 5065} |
| `supervisorPssKb` | {'int': 5065} |
| `uaGovernorPssKb` | {'int': 5065} |
| `unrecognizedNodeProcesses` | {'int': 5065} |
| `unrecognizedNodePssKb` | {'int': 5065} |
| `webBotAuthPssKb` | {'int': 5065} |
| `windowRouterPssKb` | {'int': 5065} |
| `xfcePanelPssKb` | {'int': 5065} |
| `xvfbPssKb` | {'int': 5065} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1140} |
| `kind` | {'str': 1140} |
| `source` | {'str': 1140} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5065 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
