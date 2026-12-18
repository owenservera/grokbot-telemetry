# sandbox_telemetry_parse — 2026-12-18 13:02:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5820936 lines=12626
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5677 |
| `process_role_sample` | 5677 |
| `store_fuse_start` | 1262 |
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
| `chromeBrowserPssKb` | {'int': 5677} |
| `chromeGpuPssKb` | {'int': 5677} |
| `chromeOtherPssKb` | {'int': 5677} |
| `chromeProcesses` | {'int': 5677} |
| `chromeProfiles` | {'int': 5677} |
| `chromeRendererMaxPssKb` | {'int': 5677} |
| `chromeRendererPssKb` | {'int': 5677} |
| `chromeRenderers` | {'int': 5677} |
| `chromeTabs` | {'int': 5677} |
| `chromeTabsProbedProfiles` | {'int': 5677} |
| `chromeUtilityPssKb` | {'int': 5677} |
| `desktopPssKb` | {'int': 5677} |
| `hostPssKb` | {'int': 5677} |
| `kind` | {'str': 5677} |
| `memAvailableKb` | {'int': 5677} |
| `memTotalKb` | {'int': 5677} |
| `otherPssKb` | {'int': 5677} |
| `processes` | {'int': 5677} |
| `pssFallbackProcesses` | {'int': 5677} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5677} |
| `boundedLogPssKb` | {'int': 5677} |
| `boxNodeOtherPssKb` | {'int': 5677} |
| `cookiePersistPssKb` | {'int': 5677} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5677} |
| `execDaemonWindowProcesses` | {'int': 5677} |
| `execDaemonWindowPssKb` | {'int': 5677} |
| `kind` | {'str': 5677} |
| `playwrightServerPssKb` | {'int': 5677} |
| `playwrightWorkerPssKb` | {'int': 5677} |
| `sandHostPssKb` | {'int': 5677} |
| `sessionSyncPssKb` | {'int': 5677} |
| `supervisorPssKb` | {'int': 5677} |
| `uaGovernorPssKb` | {'int': 5677} |
| `unrecognizedNodeProcesses` | {'int': 5677} |
| `unrecognizedNodePssKb` | {'int': 5677} |
| `webBotAuthPssKb` | {'int': 5677} |
| `windowRouterPssKb` | {'int': 5677} |
| `xfcePanelPssKb` | {'int': 5677} |
| `xvfbPssKb` | {'int': 5677} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1262} |
| `kind` | {'str': 1262} |
| `source` | {'str': 1262} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5677 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
