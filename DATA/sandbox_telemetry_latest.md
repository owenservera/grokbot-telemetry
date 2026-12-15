# sandbox_telemetry_parse — 2026-12-15 02:03:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2145970 lines=4715
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2095 |
| `process_role_sample` | 2095 |
| `store_fuse_start` | 517 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2095} |
| `chromeGpuPssKb` | {'int': 2095} |
| `chromeOtherPssKb` | {'int': 2095} |
| `chromeProcesses` | {'int': 2095} |
| `chromeProfiles` | {'int': 2095} |
| `chromeRendererMaxPssKb` | {'int': 2095} |
| `chromeRendererPssKb` | {'int': 2095} |
| `chromeRenderers` | {'int': 2095} |
| `chromeTabs` | {'int': 2095} |
| `chromeTabsProbedProfiles` | {'int': 2095} |
| `chromeUtilityPssKb` | {'int': 2095} |
| `desktopPssKb` | {'int': 2095} |
| `hostPssKb` | {'int': 2095} |
| `kind` | {'str': 2095} |
| `memAvailableKb` | {'int': 2095} |
| `memTotalKb` | {'int': 2095} |
| `otherPssKb` | {'int': 2095} |
| `processes` | {'int': 2095} |
| `pssFallbackProcesses` | {'int': 2095} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2095} |
| `boundedLogPssKb` | {'int': 2095} |
| `boxNodeOtherPssKb` | {'int': 2095} |
| `cookiePersistPssKb` | {'int': 2095} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2095} |
| `execDaemonWindowProcesses` | {'int': 2095} |
| `execDaemonWindowPssKb` | {'int': 2095} |
| `kind` | {'str': 2095} |
| `playwrightServerPssKb` | {'int': 2095} |
| `playwrightWorkerPssKb` | {'int': 2095} |
| `sandHostPssKb` | {'int': 2095} |
| `sessionSyncPssKb` | {'int': 2095} |
| `supervisorPssKb` | {'int': 2095} |
| `uaGovernorPssKb` | {'int': 2095} |
| `unrecognizedNodeProcesses` | {'int': 2095} |
| `unrecognizedNodePssKb` | {'int': 2095} |
| `webBotAuthPssKb` | {'int': 2095} |
| `windowRouterPssKb` | {'int': 2095} |
| `xfcePanelPssKb` | {'int': 2095} |
| `xvfbPssKb` | {'int': 2095} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 517} |
| `kind` | {'str': 517} |
| `source` | {'str': 517} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2095 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
