# sandbox_telemetry_parse — 2026-12-23 02:43:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8126967 lines=17636
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7927 |
| `process_role_sample` | 7927 |
| `store_fuse_start` | 1770 |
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
| `chromeBrowserPssKb` | {'int': 7927} |
| `chromeGpuPssKb` | {'int': 7927} |
| `chromeOtherPssKb` | {'int': 7927} |
| `chromeProcesses` | {'int': 7927} |
| `chromeProfiles` | {'int': 7927} |
| `chromeRendererMaxPssKb` | {'int': 7927} |
| `chromeRendererPssKb` | {'int': 7927} |
| `chromeRenderers` | {'int': 7927} |
| `chromeTabs` | {'int': 7927} |
| `chromeTabsProbedProfiles` | {'int': 7927} |
| `chromeUtilityPssKb` | {'int': 7927} |
| `desktopPssKb` | {'int': 7927} |
| `hostPssKb` | {'int': 7927} |
| `kind` | {'str': 7927} |
| `memAvailableKb` | {'int': 7927} |
| `memTotalKb` | {'int': 7927} |
| `otherPssKb` | {'int': 7927} |
| `processes` | {'int': 7927} |
| `pssFallbackProcesses` | {'int': 7927} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7927} |
| `boundedLogPssKb` | {'int': 7927} |
| `boxNodeOtherPssKb` | {'int': 7927} |
| `cookiePersistPssKb` | {'int': 7927} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7927} |
| `execDaemonWindowProcesses` | {'int': 7927} |
| `execDaemonWindowPssKb` | {'int': 7927} |
| `kind` | {'str': 7927} |
| `playwrightServerPssKb` | {'int': 7927} |
| `playwrightWorkerPssKb` | {'int': 7927} |
| `sandHostPssKb` | {'int': 7927} |
| `sessionSyncPssKb` | {'int': 7927} |
| `supervisorPssKb` | {'int': 7927} |
| `uaGovernorPssKb` | {'int': 7927} |
| `unrecognizedNodeProcesses` | {'int': 7927} |
| `unrecognizedNodePssKb` | {'int': 7927} |
| `webBotAuthPssKb` | {'int': 7927} |
| `windowRouterPssKb` | {'int': 7927} |
| `xfcePanelPssKb` | {'int': 7927} |
| `xvfbPssKb` | {'int': 7927} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1770} |
| `kind` | {'str': 1770} |
| `source` | {'str': 1770} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7927 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
