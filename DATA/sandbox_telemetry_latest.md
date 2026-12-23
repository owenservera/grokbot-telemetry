# sandbox_telemetry_parse — 2026-12-23 03:34:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8168801 lines=17723
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7968 |
| `process_role_sample` | 7968 |
| `store_fuse_start` | 1775 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7968} |
| `chromeGpuPssKb` | {'int': 7968} |
| `chromeOtherPssKb` | {'int': 7968} |
| `chromeProcesses` | {'int': 7968} |
| `chromeProfiles` | {'int': 7968} |
| `chromeRendererMaxPssKb` | {'int': 7968} |
| `chromeRendererPssKb` | {'int': 7968} |
| `chromeRenderers` | {'int': 7968} |
| `chromeTabs` | {'int': 7968} |
| `chromeTabsProbedProfiles` | {'int': 7968} |
| `chromeUtilityPssKb` | {'int': 7968} |
| `desktopPssKb` | {'int': 7968} |
| `hostPssKb` | {'int': 7968} |
| `kind` | {'str': 7968} |
| `memAvailableKb` | {'int': 7968} |
| `memTotalKb` | {'int': 7968} |
| `otherPssKb` | {'int': 7968} |
| `processes` | {'int': 7968} |
| `pssFallbackProcesses` | {'int': 7968} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7968} |
| `boundedLogPssKb` | {'int': 7968} |
| `boxNodeOtherPssKb` | {'int': 7968} |
| `cookiePersistPssKb` | {'int': 7968} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7968} |
| `execDaemonWindowProcesses` | {'int': 7968} |
| `execDaemonWindowPssKb` | {'int': 7968} |
| `kind` | {'str': 7968} |
| `playwrightServerPssKb` | {'int': 7968} |
| `playwrightWorkerPssKb` | {'int': 7968} |
| `sandHostPssKb` | {'int': 7968} |
| `sessionSyncPssKb` | {'int': 7968} |
| `supervisorPssKb` | {'int': 7968} |
| `uaGovernorPssKb` | {'int': 7968} |
| `unrecognizedNodeProcesses` | {'int': 7968} |
| `unrecognizedNodePssKb` | {'int': 7968} |
| `webBotAuthPssKb` | {'int': 7968} |
| `windowRouterPssKb` | {'int': 7968} |
| `xfcePanelPssKb` | {'int': 7968} |
| `xvfbPssKb` | {'int': 7968} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1775} |
| `kind` | {'str': 1775} |
| `source` | {'str': 1775} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7968 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
