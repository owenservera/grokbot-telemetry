# sandbox_telemetry_parse — 2026-12-17 07:12:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4487397 lines=9759
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4375 |
| `process_role_sample` | 4375 |
| `store_fuse_start` | 999 |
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
| `chromeBrowserPssKb` | {'int': 4375} |
| `chromeGpuPssKb` | {'int': 4375} |
| `chromeOtherPssKb` | {'int': 4375} |
| `chromeProcesses` | {'int': 4375} |
| `chromeProfiles` | {'int': 4375} |
| `chromeRendererMaxPssKb` | {'int': 4375} |
| `chromeRendererPssKb` | {'int': 4375} |
| `chromeRenderers` | {'int': 4375} |
| `chromeTabs` | {'int': 4375} |
| `chromeTabsProbedProfiles` | {'int': 4375} |
| `chromeUtilityPssKb` | {'int': 4375} |
| `desktopPssKb` | {'int': 4375} |
| `hostPssKb` | {'int': 4375} |
| `kind` | {'str': 4375} |
| `memAvailableKb` | {'int': 4375} |
| `memTotalKb` | {'int': 4375} |
| `otherPssKb` | {'int': 4375} |
| `processes` | {'int': 4375} |
| `pssFallbackProcesses` | {'int': 4375} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4375} |
| `boundedLogPssKb` | {'int': 4375} |
| `boxNodeOtherPssKb` | {'int': 4375} |
| `cookiePersistPssKb` | {'int': 4375} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4375} |
| `execDaemonWindowProcesses` | {'int': 4375} |
| `execDaemonWindowPssKb` | {'int': 4375} |
| `kind` | {'str': 4375} |
| `playwrightServerPssKb` | {'int': 4375} |
| `playwrightWorkerPssKb` | {'int': 4375} |
| `sandHostPssKb` | {'int': 4375} |
| `sessionSyncPssKb` | {'int': 4375} |
| `supervisorPssKb` | {'int': 4375} |
| `uaGovernorPssKb` | {'int': 4375} |
| `unrecognizedNodeProcesses` | {'int': 4375} |
| `unrecognizedNodePssKb` | {'int': 4375} |
| `webBotAuthPssKb` | {'int': 4375} |
| `windowRouterPssKb` | {'int': 4375} |
| `xfcePanelPssKb` | {'int': 4375} |
| `xvfbPssKb` | {'int': 4375} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 999} |
| `kind` | {'str': 999} |
| `source` | {'str': 999} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4375 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
