# sandbox_telemetry_parse — 2026-12-17 02:14:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4262353 lines=9273
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4156 |
| `process_role_sample` | 4156 |
| `store_fuse_start` | 951 |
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
| `chromeBrowserPssKb` | {'int': 4156} |
| `chromeGpuPssKb` | {'int': 4156} |
| `chromeOtherPssKb` | {'int': 4156} |
| `chromeProcesses` | {'int': 4156} |
| `chromeProfiles` | {'int': 4156} |
| `chromeRendererMaxPssKb` | {'int': 4156} |
| `chromeRendererPssKb` | {'int': 4156} |
| `chromeRenderers` | {'int': 4156} |
| `chromeTabs` | {'int': 4156} |
| `chromeTabsProbedProfiles` | {'int': 4156} |
| `chromeUtilityPssKb` | {'int': 4156} |
| `desktopPssKb` | {'int': 4156} |
| `hostPssKb` | {'int': 4156} |
| `kind` | {'str': 4156} |
| `memAvailableKb` | {'int': 4156} |
| `memTotalKb` | {'int': 4156} |
| `otherPssKb` | {'int': 4156} |
| `processes` | {'int': 4156} |
| `pssFallbackProcesses` | {'int': 4156} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4156} |
| `boundedLogPssKb` | {'int': 4156} |
| `boxNodeOtherPssKb` | {'int': 4156} |
| `cookiePersistPssKb` | {'int': 4156} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4156} |
| `execDaemonWindowProcesses` | {'int': 4156} |
| `execDaemonWindowPssKb` | {'int': 4156} |
| `kind` | {'str': 4156} |
| `playwrightServerPssKb` | {'int': 4156} |
| `playwrightWorkerPssKb` | {'int': 4156} |
| `sandHostPssKb` | {'int': 4156} |
| `sessionSyncPssKb` | {'int': 4156} |
| `supervisorPssKb` | {'int': 4156} |
| `uaGovernorPssKb` | {'int': 4156} |
| `unrecognizedNodeProcesses` | {'int': 4156} |
| `unrecognizedNodePssKb` | {'int': 4156} |
| `webBotAuthPssKb` | {'int': 4156} |
| `windowRouterPssKb` | {'int': 4156} |
| `xfcePanelPssKb` | {'int': 4156} |
| `xvfbPssKb` | {'int': 4156} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 951} |
| `kind` | {'str': 951} |
| `source` | {'str': 951} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4156 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
