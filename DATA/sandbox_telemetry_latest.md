# sandbox_telemetry_parse — 2026-12-16 00:01:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3093820 lines=6773
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3017 |
| `process_role_sample` | 3017 |
| `store_fuse_start` | 729 |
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
| `chromeBrowserPssKb` | {'int': 3017} |
| `chromeGpuPssKb` | {'int': 3017} |
| `chromeOtherPssKb` | {'int': 3017} |
| `chromeProcesses` | {'int': 3017} |
| `chromeProfiles` | {'int': 3017} |
| `chromeRendererMaxPssKb` | {'int': 3017} |
| `chromeRendererPssKb` | {'int': 3017} |
| `chromeRenderers` | {'int': 3017} |
| `chromeTabs` | {'int': 3017} |
| `chromeTabsProbedProfiles` | {'int': 3017} |
| `chromeUtilityPssKb` | {'int': 3017} |
| `desktopPssKb` | {'int': 3017} |
| `hostPssKb` | {'int': 3017} |
| `kind` | {'str': 3017} |
| `memAvailableKb` | {'int': 3017} |
| `memTotalKb` | {'int': 3017} |
| `otherPssKb` | {'int': 3017} |
| `processes` | {'int': 3017} |
| `pssFallbackProcesses` | {'int': 3017} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3017} |
| `boundedLogPssKb` | {'int': 3017} |
| `boxNodeOtherPssKb` | {'int': 3017} |
| `cookiePersistPssKb` | {'int': 3017} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3017} |
| `execDaemonWindowProcesses` | {'int': 3017} |
| `execDaemonWindowPssKb` | {'int': 3017} |
| `kind` | {'str': 3017} |
| `playwrightServerPssKb` | {'int': 3017} |
| `playwrightWorkerPssKb` | {'int': 3017} |
| `sandHostPssKb` | {'int': 3017} |
| `sessionSyncPssKb` | {'int': 3017} |
| `supervisorPssKb` | {'int': 3017} |
| `uaGovernorPssKb` | {'int': 3017} |
| `unrecognizedNodeProcesses` | {'int': 3017} |
| `unrecognizedNodePssKb` | {'int': 3017} |
| `webBotAuthPssKb` | {'int': 3017} |
| `windowRouterPssKb` | {'int': 3017} |
| `xfcePanelPssKb` | {'int': 3017} |
| `xvfbPssKb` | {'int': 3017} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 729} |
| `kind` | {'str': 729} |
| `source` | {'str': 729} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3017 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
