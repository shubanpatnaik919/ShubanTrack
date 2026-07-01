const ComponentFunction = function() {
  // @section:imports @depends:[]
  var React = require('react');
  var useState = React.useState;
  var useEffect = React.useEffect;
  var useContext = React.useContext;
  var useMemo = React.useMemo;
  var useCallback = React.useCallback;
  var useRef = React.useRef;
  var RN = require('react-native');
  var View = RN.View;
  var Text = RN.Text;
  var StyleSheet = RN.StyleSheet;
  var TouchableOpacity = RN.TouchableOpacity;
  var ScrollView = RN.ScrollView;
  var TextInput = RN.TextInput;
  var Modal = RN.Modal;
  var Alert = RN.Alert;
  var Platform = RN.Platform;
  var StatusBar = RN.StatusBar;
  var ActivityIndicator = RN.ActivityIndicator;
  var FlatList = RN.FlatList;
  var Dimensions = RN.Dimensions;
  var Ionicons = require('@react-native-vector-icons/ionicons').Ionicons;
  var MaterialIcons = require('@react-native-vector-icons/material-icons').MaterialIcons;
  var createBottomTabNavigator = require('@react-navigation/bottom-tabs').createBottomTabNavigator;
  var useSafeAreaInsets = require('react-native-safe-area-context').useSafeAreaInsets;
  var platformHooks = require('platform-hooks');
  var useQuery = platformHooks.useQuery;
  var useMutation = platformHooks.useMutation;
  var useStorage = platformHooks.useStorage;
  var useLocation = platformHooks.useLocation;
  var useMaps = platformHooks.useMaps;
  // @end:imports

  // @section:theme @depends:[]
  var primaryColor = '#2E86AB';
  var accentColor = '#F18F01';
  var backgroundColor = '#F0F4F8';
  var cardColor = '#FFFFFF';
  var textPrimary = '#1A2639';
  var textSecondary = '#6B7A8D';
  var successColor = '#10B981';
  var errorColor = '#EF4444';
  var TAB_MENU_HEIGHT = Platform.OS === 'web' ? 56 : 49;
  var SCROLL_EXTRA_PADDING = 16;
  var WEB_TAB_MENU_PADDING = 90;
  var FAB_SPACING = 16;
  var HEADER_HEIGHT = 60;
  var FIXED_FAMILY_ID = 'f1a2b3c4-d5e6-7890-abcd-ef1234567890';
  var CURRENT_MEMBER_ID = 'a1b2c3d4-e5f6-7890-abcd-123456789abc';
  var DEFAULT_USER = { name: 'Me', memberId: CURRENT_MEMBER_ID, familyId: FIXED_FAMILY_ID, setupDone: false };
  var MEMBER_COLORS = ['#2E86AB', '#F18F01', '#E84855', '#3BB273', '#7B2D8B', '#FF6B35', '#1B998B', '#C5283D'];
  // @end:theme

  // @section:navigation-setup @depends:[]
  var Tab = createBottomTabNavigator();
  // @end:navigation-setup

  // @section:ThemeContext @depends:[theme]
  var ThemeContext = React.createContext({
    theme: {
      colors: {
        primary: primaryColor,
        accent: accentColor,
        background: backgroundColor,
        card: cardColor,
        textPrimary: textPrimary,
        textSecondary: textSecondary,
        border: '#D1E4EE',
        success: successColor,
        error: errorColor,
      }
    }
  });
  var ThemeProvider = function(props) {
    var theme = useMemo(function() {
      return {
        colors: {
          primary: primaryColor,
          accent: accentColor,
          background: backgroundColor,
          card: cardColor,
          textPrimary: textPrimary,
          textSecondary: textSecondary,
          border: '#D1E4EE',
          success: successColor,
          error: errorColor,
        }
      };
    }, []);
    var value = useMemo(function() { return { theme: theme }; }, [theme]);
    return React.createElement(ThemeContext.Provider, { value: value }, props.children);
  };
  var useTheme = function() { return useContext(ThemeContext); };
  // @end:ThemeContext

  // @section:SetupModal @depends:[ThemeContext,styles]
  var SetupModal = function(props) {
    var visible = props.visible;
    var onSave = props.onSave;
    var themeCtx = useTheme();
    var theme = themeCtx.theme;
    var insets = useSafeAreaInsets();
    var nameState = useState('');
    var name = nameState[0];
    var setName = nameState[1];
    var handleSave = function() {
      if (!name.trim()) {
        Platform.OS === 'web' ? window.alert('Please enter your name') : Alert.alert('Required', 'Please enter your name');
        return;
      }
      onSave(name.trim());
    };
    return React.createElement(Modal, { visible: visible, transparent: true, animationType: 'slide', onRequestClose: function() {} },
      React.createElement(View, { style: { flex: 1, justifyContent: 'center', alignItems: 'center', backgroundColor: 'rgba(0,0,0,0.6)', paddingTop: insets.top } },
        React.createElement(View, { style: { backgroundColor: theme.colors.card, borderRadius: 20, padding: 28, marginHorizontal: 24, width: '88%', shadowColor: '#000', shadowOffset: { width: 0, height: 4 }, shadowOpacity: 0.18, shadowRadius: 12, elevation: 8 }, componentId: 'setup-modal-card' },
          React.createElement(View, { style: { alignItems: 'center', marginBottom: 20 } },
            React.createElement(View, { style: { width: 64, height: 64, borderRadius: 32, backgroundColor: primaryColor + '20', alignItems: 'center', justifyContent: 'center', marginBottom: 12 } },
              React.createElement(Ionicons, { name: 'location', size: 32, color: primaryColor })
            ),
            React.createElement(Text, { style: { fontSize: 22, fontWeight: '700', color: theme.colors.textPrimary, textAlign: 'center' } }, 'Welcome to ShubanTrack'),
            React.createElement(Text, { style: { fontSize: 14, color: theme.colors.textSecondary, textAlign: 'center', marginTop: 6, lineHeight: 20 } }, 'Enter your name to start sharing your location with family')
          ),
          React.createElement(Text, { style: { fontSize: 13, fontWeight: '600', color: theme.colors.textSecondary, marginBottom: 8 } }, 'YOUR NAME'),
          React.createElement(TextInput, {
            value: name,
            onChangeText: setName,
            placeholder: 'e.g. John',
            autoCapitalize: 'words',
            autoCorrect: false,
            style: { borderWidth: 1.5, borderColor: theme.colors.border, borderRadius: 12, padding: 14, fontSize: 16, color: theme.colors.textPrimary, backgroundColor: backgroundColor, marginBottom: 20 },
            componentId: 'setup-name-input'
          }),
          React.createElement(TouchableOpacity, {
            onPress: handleSave,
            style: { backgroundColor: primaryColor, borderRadius: 12, padding: 16, alignItems: 'center' },
            componentId: 'setup-save-btn'
          },
            React.createElement(Text, { style: { color: '#FFFFFF', fontSize: 16, fontWeight: '700' } }, 'Start Tracking')
          )
        )
      )
    );
  };
  // @end:SetupModal

  // @section:AddMemberModal @depends:[ThemeContext,styles]
  var AddMemberModal = function(props) {
    var visible = props.visible;
    var onClose = props.onClose;
    var onAdd = props.onAdd;
    var themeCtx = useTheme();
    var theme = themeCtx.theme;
    var insets = useSafeAreaInsets();
    var nameState = useState('');
    var memberName = nameState[0];
    var setMemberName = nameState[1];
    var emailState = useState('');
    var memberEmail = emailState[0];
    var setMemberEmail = emailState[1];
    var handleAdd = function() {
      if (!memberName.trim()) {
        Platform.OS === 'web' ? window.alert('Please enter a name') : Alert.alert('Required', 'Please enter a name');
        return;
      }
      onAdd({ name: memberName.trim(), email: memberEmail.trim() });
      setMemberName('');
      setMemberEmail('');
    };
    var baseHeight = (Platform.OS === 'web' && typeof window !== 'undefined' && window.__thunkablePhoneFrameHeight) || Dimensions.get('window').height;
    var sheetHeight = Math.round(baseHeight * 0.55);
    return React.createElement(Modal, { visible: visible, transparent: true, animationType: 'slide', onRequestClose: onClose },
      React.createElement(View, { style: { flex: 1, justifyContent: 'flex-end', backgroundColor: 'rgba(0,0,0,0.5)' } },
        React.createElement(View, { style: { height: sheetHeight, backgroundColor: theme.colors.card, borderTopLeftRadius: 24, borderTopRightRadius: 24, padding: 24, paddingBottom: insets.bottom + 24 }, componentId: 'add-member-sheet' },
          React.createElement(View, { style: { width: 40, height: 4, backgroundColor: theme.colors.border, borderRadius: 2, alignSelf: 'center', marginBottom: 20 } }),
          React.createElement(Text, { style: { fontSize: 20, fontWeight: '700', color: theme.colors.textPrimary, marginBottom: 20 } }, 'Add Family Member'),
          React.createElement(Text, { style: { fontSize: 13, fontWeight: '600', color: theme.colors.textSecondary, marginBottom: 8 } }, 'NAME'),
          React.createElement(TextInput, {
            value: memberName,
            onChangeText: setMemberName,
            placeholder: 'Family member name',
            autoCapitalize: 'words',
            style: { borderWidth: 1.5, borderColor: theme.colors.border, borderRadius: 12, padding: 14, fontSize: 16, color: theme.colors.textPrimary, backgroundColor: backgroundColor, marginBottom: 16 },
            componentId: 'add-member-name-input'
          }),
          React.createElement(Text, { style: { fontSize: 13, fontWeight: '600', color: theme.colors.textSecondary, marginBottom: 8 } }, 'EMAIL (optional)'),
          React.createElement(TextInput, {
            value: memberEmail,
            onChangeText: setMemberEmail,
            placeholder: 'email@example.com',
            keyboardType: 'email-address',
            autoCapitalize: 'none',
            autoCorrect: false,
            style: { borderWidth: 1.5, borderColor: theme.colors.border, borderRadius: 12, padding: 14, fontSize: 16, color: theme.colors.textPrimary, backgroundColor: backgroundColor, marginBottom: 24 },
            componentId: 'add-member-email-input'
          }),
          React.createElement(View, { style: { flexDirection: 'row', gap: 12 } },
            React.createElement(TouchableOpacity, {
              onPress: onClose,
              style: { flex: 1, borderWidth: 1.5, borderColor: theme.colors.border, borderRadius: 12, padding: 14, alignItems: 'center' },
              componentId: 'add-member-cancel-btn'
            },
              React.createElement(Text, { style: { color: theme.colors.textSecondary, fontSize: 15, fontWeight: '600' } }, 'Cancel')
            ),
            React.createElement(TouchableOpacity, {
              onPress: handleAdd,
              style: { flex: 1, backgroundColor: primaryColor, borderRadius: 12, padding: 14, alignItems: 'center' },
              componentId: 'add-member-save-btn'
            },
              React.createElement(Text, { style: { color: '#FFFFFF', fontSize: 15, fontWeight: '700' } }, 'Add Member')
            )
          )
        )
      )
    );
  };
  // @end:AddMemberModal

  // @section:MapScreen-state @depends:[ThemeContext]
var useMapScreenState = function() {
    var themeCtx = useTheme();
    var theme = themeCtx.theme;
    var loadingState = useState(false);
    var isLoading = loadingState[0];
    var setIsLoading = loadingState[1];
    var lastUpdatedState = useState(null);
    var lastUpdated = lastUpdatedState[0];
    var setLastUpdated = lastUpdatedState[1];
    var locationErrorState = useState(null);
    var locationError = locationErrorState[0];
    var setLocationError = locationErrorState[1];
    var showSetupState = useState(false);
    var showSetup = showSetupState[0];
    var setShowSetup = showSetupState[1];
    var currentUserResult = useStorage('shuban_current_user', DEFAULT_USER);
    var currentUser = currentUserResult[0];
    var setCurrentUser = currentUserResult[1];
    var locationUpdatesResult = useQuery('location_updates');
    var locationUpdates = locationUpdatesResult.data;
    var locLoading = locationUpdatesResult.loading;
    var refetchLocations = locationUpdatesResult.refetch;
    var membersResult = useQuery('family_members');
    var familyMembers = membersResult.data;
    var refetchMembers = membersResult.refetch;
    var insertLocationMutation = useMutation('location_updates', 'insert');
    var insertLocation = insertLocationMutation.mutate;
    var updateLocationMutation = useMutation('location_updates', 'update');
    var updateLocation = updateLocationMutation.mutate;
    var mapRegionState = useState({ latitude: 37.7749, longitude: -122.4194, latitudeDelta: 0.08, longitudeDelta: 0.08 });
    var mapRegion = mapRegionState[0];
    var setMapRegion = mapRegionState[1];
    return {
      theme: theme,
      isLoading: isLoading,
      setIsLoading: setIsLoading,
      lastUpdated: lastUpdated,
      setLastUpdated: setLastUpdated,
      locationError: locationError,
      setLocationError: setLocationError,
      showSetup: showSetup,
      setShowSetup: setShowSetup,
      currentUser: currentUser,
      setCurrentUser: setCurrentUser,
      locationUpdates: locationUpdates,
      locLoading: locLoading,
      refetchLocations: refetchLocations,
      familyMembers: familyMembers,
      refetchMembers: refetchMembers,
      insertLocation: insertLocation,
      updateLocation: updateLocation,
      mapRegion: mapRegion,
      setMapRegion: setMapRegion,
    };
  };
// @end:MapScreen-state

  // @section:MapScreen @depends:[MapScreen-state,ThemeContext,SetupModal,styles]
var MapScreen = function(props) {
    var state = useMapScreenState();
    var insets = useSafeAreaInsets();
    var locationHook = useLocation();
    var getCurrentLocation = locationHook.getCurrentLocation;
    var mapsHook = useMaps({ latitude: 37.7749, longitude: -122.4194, latitudeDelta: 0.08, longitudeDelta: 0.08 });
    var MapView = mapsHook.MapView;
    var Marker = mapsHook.Marker;
    var Callout = mapsHook.Callout;
    var mapRef = mapsHook.mapRef;
    var timerRef = useRef(null);
    var hasInitializedRef = useRef(false);

    var saveLocationForCurrentUser = useCallback(function(lat, lng, acc) {
      if (!state.currentUser || !state.currentUser.setupDone) return;
      var memberId = state.currentUser.memberId;
      var familyId = state.currentUser.familyId;
      var now = new Date().toISOString();
      var existing = state.locationUpdates && state.locationUpdates.find(function(lu) { return lu.member_id === memberId; });
      if (existing) {
        state.updateLocation({ id: existing.id, data: { latitude: lat, longitude: lng, accuracy: acc || null, last_updated_at: now } }).then(function() {
          state.refetchLocations();
          state.setLastUpdated(new Date());
        }).catch(function() {});
      } else {
        state.insertLocation({ member_id: memberId, family_id: familyId, latitude: lat, longitude: lng, accuracy: acc || null, last_updated_at: now }).then(function() {
          state.refetchLocations();
          state.setLastUpdated(new Date());
        }).catch(function() {});
      }
    }, [state.currentUser, state.locationUpdates]);

    var fetchAndSaveLocation = useCallback(function() {
      if (!state.currentUser || !state.currentUser.setupDone) return;
      state.setIsLoading(true);
      state.setLocationError(null);
      getCurrentLocation().then(function(result) {
        state.setIsLoading(false);
        if (result.error) {
          state.setLocationError(result.error);
          return;
        }
        saveLocationForCurrentUser(result.latitude, result.longitude, result.accuracy);
        var newRegion = { latitude: result.latitude, longitude: result.longitude, latitudeDelta: 0.05, longitudeDelta: 0.05 };
        state.setMapRegion(newRegion);
        if (mapRef && mapRef.current && mapRef.current.animateToRegion) {
          mapRef.current.animateToRegion(newRegion, 800);
        }
      }, function() {
        state.setIsLoading(false);
        state.setLocationError('Could not get location');
      });
    }, [state.currentUser, getCurrentLocation, saveLocationForCurrentUser, state.setMapRegion]);

    useEffect(function() {
      if (!state.currentUser || !state.currentUser.setupDone) {
        state.setShowSetup(true);
        return;
      }
      if (!hasInitializedRef.current) {
        hasInitializedRef.current = true;
        fetchAndSaveLocation();
      }
      timerRef.current = setInterval(function() {
        fetchAndSaveLocation();
      }, 5 * 60 * 1000);
      return function() {
        if (timerRef.current) clearInterval(timerRef.current);
      };
    }, [state.currentUser, fetchAndSaveLocation]);

    var handleManualRefresh = useCallback(function() {
      state.refetchLocations();
      state.refetchMembers();
      fetchAndSaveLocation();
    }, [fetchAndSaveLocation, state.refetchLocations, state.refetchMembers]);

    var handleSetupSave = useCallback(function(name) {
      state.setCurrentUser(function(prev) {
        return Object.assign({}, prev, { name: name, setupDone: true });
      });
      state.setShowSetup(false);
    }, [state.setCurrentUser, state.setShowSetup]);

    var allMembers = useMemo(function() {
      var members = [];
      if (state.currentUser && state.currentUser.setupDone) {
        members.push({ id: state.currentUser.memberId, display_name: state.currentUser.name, isCurrentUser: true });
      }
      if (state.familyMembers && state.familyMembers.length > 0) {
        state.familyMembers.forEach(function(m) {
          if (m.id !== state.currentUser.memberId) {
            members.push(Object.assign({}, m, { isCurrentUser: false }));
          }
        });
      }
      return members;
    }, [state.currentUser, state.familyMembers]);

    var markersWithLocation = useMemo(function() {
      var result = [];
      allMembers.forEach(function(member, idx) {
        var locUpdate = state.locationUpdates && state.locationUpdates.find(function(lu) { return lu.member_id === member.id; });
        if (locUpdate && typeof locUpdate.latitude === 'number' && typeof locUpdate.longitude === 'number' && isFinite(locUpdate.latitude) && isFinite(locUpdate.longitude)) {
          result.push({
            member: member,
            location: locUpdate,
            color: MEMBER_COLORS[idx % MEMBER_COLORS.length],
          });
        }
      });
      return result;
    }, [allMembers, state.locationUpdates]);

    var formatTime = function(ts) {
      if (!ts) return 'Unknown';
      var d = new Date(ts);
      return d.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
    };

    var formatLastUpdated = function(d) {
      if (!d) return '';
      return 'Updated ' + d.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
    };

    var windowHeight = Dimensions.get('window').height;
    var mapHeight = windowHeight - insets.top - HEADER_HEIGHT - TAB_MENU_HEIGHT - insets.bottom;

    var validMapRegion = state.mapRegion && typeof state.mapRegion.latitude === 'number' && typeof state.mapRegion.longitude === 'number' && isFinite(state.mapRegion.latitude) && isFinite(state.mapRegion.longitude)
      ? state.mapRegion
      : { latitude: 37.7749, longitude: -122.4194, latitudeDelta: 0.08, longitudeDelta: 0.08 };

    return React.createElement(View, { style: { flex: 1, backgroundColor: state.theme.colors.background }, componentId: 'map-screen' },
      React.createElement(StatusBar, { barStyle: 'light-content', backgroundColor: primaryColor }),
      React.createElement(View, { style: { height: HEADER_HEIGHT + insets.top, paddingTop: insets.top, backgroundColor: primaryColor, flexDirection: 'row', alignItems: 'center', paddingHorizontal: 16, shadowColor: '#000', shadowOffset: { width: 0, height: 2 }, shadowOpacity: 0.15, shadowRadius: 4, elevation: 6 }, componentId: 'map-header' },
        React.createElement(View, { style: { flexDirection: 'row', alignItems: 'center', flex: 1 } },
          React.createElement(Ionicons, { name: 'location', size: 22, color: '#FFFFFF' }),
          React.createElement(Text, { style: { color: '#FFFFFF', fontSize: 20, fontWeight: '800', marginLeft: 8, letterSpacing: 0.5 }, componentId: 'app-name-title' }, 'ShubanTrack')
        ),
        state.isLoading
          ? React.createElement(ActivityIndicator, { color: '#FFFFFF', size: 'small', style: { marginRight: 4 } })
          : null,
        state.lastUpdated
          ? React.createElement(Text, { style: { color: 'rgba(255,255,255,0.8)', fontSize: 11, marginRight: 8 } }, formatLastUpdated(state.lastUpdated))
          : null,
        React.createElement(TouchableOpacity, {
          onPress: handleManualRefresh,
          style: { backgroundColor: 'rgba(255,255,255,0.2)', borderRadius: 10, padding: 8, flexDirection: 'row', alignItems: 'center' },
          componentId: 'refresh-btn'
        },
          React.createElement(Ionicons, { name: 'refresh', size: 18, color: '#FFFFFF' }),
          React.createElement(Text, { style: { color: '#FFFFFF', fontSize: 12, fontWeight: '600', marginLeft: 4 } }, 'Refresh')
        )
      ),
      state.locationError
        ? React.createElement(View, { style: { backgroundColor: '#FEF2F2', paddingVertical: 8, paddingHorizontal: 16, flexDirection: 'row', alignItems: 'center' }, componentId: 'location-error-bar' },
            React.createElement(Ionicons, { name: 'alert-circle', size: 16, color: errorColor }),
            React.createElement(Text, { style: { color: errorColor, fontSize: 13, marginLeft: 6, flex: 1 } }, 'Location error: ' + state.locationError)
          )
        : null,
      React.createElement(View, { style: { flex: 1 }, componentId: 'map-container' },
        React.createElement(MapView, {
          ref: mapRef,
          provider: 'google',
          style: { width: '100%', height: Platform.OS === 'web' ? mapHeight : undefined, flex: Platform.OS === 'web' ? undefined : 1 },
          region: validMapRegion,
          onRegionChangeComplete: state.setMapRegion,
          showsUserLocation: false,
          showsMyLocationButton: false,
        },
          markersWithLocation.map(function(item, idx) {
            return React.createElement(Marker, {
              key: item.member.id,
              coordinate: { latitude: item.location.latitude, longitude: item.location.longitude },
              title: item.member.display_name || item.member.name,
              description: 'Last seen: ' + formatTime(item.location.last_updated_at),
              pinColor: item.color,
            },
              React.createElement(View, { style: { alignItems: 'center' }, componentId: 'marker-' + idx },
                React.createElement(View, { style: { backgroundColor: item.color, borderRadius: 20, width: 36, height: 36, alignItems: 'center', justifyContent: 'center', borderWidth: 2.5, borderColor: '#FFFFFF', shadowColor: '#000', shadowOffset: { width: 0, height: 2 }, shadowOpacity: 0.3, shadowRadius: 3, elevation: 5 } },
                  React.createElement(Text, { style: { color: '#FFFFFF', fontSize: 14, fontWeight: '800' } }, (item.member.display_name || item.member.name || '?').charAt(0).toUpperCase())
                ),
                React.createElement(View, { style: { width: 0, height: 0, borderLeftWidth: 6, borderRightWidth: 6, borderTopWidth: 8, borderLeftColor: 'transparent', borderRightColor: 'transparent', borderTopColor: item.color, marginTop: -1 } })
              ),
              React.createElement(Callout, { tooltip: false },
                React.createElement(View, { style: { padding: 8, minWidth: 120 } },
                  React.createElement(Text, { style: { fontWeight: '700', color: textPrimary, fontSize: 14 } }, item.member.display_name || item.member.name),
                  React.createElement(Text, { style: { color: textSecondary, fontSize: 12, marginTop: 2 } }, 'Last seen: ' + formatTime(item.location.last_updated_at)),
                  React.createElement(Text, { style: { color: textSecondary, fontSize: 11, marginTop: 1 } }, item.location.latitude.toFixed(4) + ', ' + item.location.longitude.toFixed(4))
                )
              )
            );
          })
        )
      ),
      markersWithLocation.length === 0 && !state.isLoading && state.currentUser && state.currentUser.setupDone
        ? React.createElement(View, { style: { position: 'absolute', bottom: TAB_MENU_HEIGHT + insets.bottom + 16, left: 16, right: 16, backgroundColor: 'rgba(255,255,255,0.95)', borderRadius: 12, padding: 14, flexDirection: 'row', alignItems: 'center', shadowColor: '#000', shadowOffset: { width: 0, height: 2 }, shadowOpacity: 0.12, shadowRadius: 6, elevation: 4 }, componentId: 'no-location-hint' },
            React.createElement(Ionicons, { name: 'information-circle', size: 20, color: primaryColor }),
            React.createElement(Text, { style: { flex: 1, color: textPrimary, fontSize: 13, marginLeft: 10, lineHeight: 18 } }, 'Tap Refresh to fetch your current location. Auto-updates every 5 minutes.')
          )
        : null,
      React.createElement(SetupModal, { visible: state.showSetup, onSave: handleSetupSave })
    );
  };
// @end:MapScreen

  // @section:MembersScreen-state @depends:[ThemeContext]
  var useMembersScreenState = function() {
    var themeCtx = useTheme();
    var theme = themeCtx.theme;
    var showAddState = useState(false);
    var showAdd = showAddState[0];
    var setShowAdd = showAddState[1];
    var currentUserResult = useStorage('shuban_current_user', DEFAULT_USER);
    var currentUser = currentUserResult[0];
    var membersResult = useQuery('family_members');
    var familyMembers = membersResult.data;
    var membersLoading = membersResult.loading;
    var refetchMembers = membersResult.refetch;
    var locationUpdatesResult = useQuery('location_updates');
    var locationUpdates = locationUpdatesResult.data;
    var refetchLocations = locationUpdatesResult.refetch;
    var insertMemberMutation = useMutation('family_members', 'insert');
    var insertMember = insertMemberMutation.mutate;
    var deleteMemberMutation = useMutation('family_members', 'delete');
    var deleteMember = deleteMemberMutation.mutate;
    var deleteLocationMutation = useMutation('location_updates', 'delete');
    var deleteLocation = deleteLocationMutation.mutate;
    return {
      theme: theme,
      showAdd: showAdd,
      setShowAdd: setShowAdd,
      currentUser: currentUser,
      familyMembers: familyMembers,
      membersLoading: membersLoading,
      refetchMembers: refetchMembers,
      locationUpdates: locationUpdates,
      refetchLocations: refetchLocations,
      insertMember: insertMember,
      deleteMember: deleteMember,
      deleteLocation: deleteLocation,
    };
  };
  // @end:MembersScreen-state

  // @section:MembersScreen @depends:[MembersScreen-state,ThemeContext,AddMemberModal,styles]
  var MembersScreen = function(props) {
    var state = useMembersScreenState();
    var insets = useSafeAreaInsets();
    var scrollBottomPadding = Platform.OS === 'web' ? WEB_TAB_MENU_PADDING : (TAB_MENU_HEIGHT + insets.bottom + SCROLL_EXTRA_PADDING);

    var handleAddMember = useCallback(function(memberData) {
      var newId = 'mem-' + Date.now() + '-' + Math.random().toString(36).substr(2, 9);
      state.insertMember({
        id: newId,
        family_id: FIXED_FAMILY_ID,
        owner_id: CURRENT_MEMBER_ID,
        display_name: memberData.name,
        email: memberData.email || '',
        role: 'member',
      }).then(function() {
        state.refetchMembers();
        state.setShowAdd(false);
      }).catch(function(err) {
        Platform.OS === 'web' ? window.alert('Error adding member') : Alert.alert('Error', 'Could not add member');
      });
    }, [state.insertMember, state.refetchMembers, state.setShowAdd]);

    var handleDeleteMember = useCallback(function(memberId, memberName) {
      var doDelete = function() {
        var locToDelete = state.locationUpdates && state.locationUpdates.find(function(lu) { return lu.member_id === memberId; });
        if (locToDelete) {
          state.deleteLocation({ id: locToDelete.id }).then(function() { state.refetchLocations(); }).catch(function() {});
        }
        state.deleteMember({ id: memberId }).then(function() {
          state.refetchMembers();
        }).catch(function(err) {
          Platform.OS === 'web' ? window.alert('Error removing member') : Alert.alert('Error', 'Could not remove member');
        });
      };
      if (Platform.OS === 'web') {
        if (window.confirm('Remove ' + memberName + ' from family?')) doDelete();
      } else {
        Alert.alert('Remove Member', 'Remove ' + memberName + ' from family?', [
          { text: 'Cancel', style: 'cancel' },
          { text: 'Remove', style: 'destructive', onPress: doDelete }
        ]);
      }
    }, [state.deleteMember, state.deleteLocation, state.locationUpdates, state.refetchMembers, state.refetchLocations]);

    var getLastLocation = function(memberId) {
      if (!state.locationUpdates) return null;
      return state.locationUpdates.find(function(lu) { return lu.member_id === memberId; });
    };

    var formatTime = function(ts) {
      if (!ts) return null;
      var d = new Date(ts);
      return d.toLocaleString([], { month: 'short', day: 'numeric', hour: '2-digit', minute: '2-digit' });
    };

    var allDisplayMembers = useMemo(function() {
      var list = [];
      if (state.currentUser && state.currentUser.setupDone) {
        list.push({ id: state.currentUser.memberId, display_name: state.currentUser.name, role: 'You', isCurrentUser: true });
      }
      if (state.familyMembers && state.familyMembers.length > 0) {
        state.familyMembers.forEach(function(m) {
          list.push(Object.assign({}, m, { isCurrentUser: false }));
        });
      }
      return list;
    }, [state.currentUser, state.familyMembers]);

    var renderMemberItem = function(item, idx) {
      var loc = getLastLocation(item.id);
      var color = MEMBER_COLORS[idx % MEMBER_COLORS.length];
      return React.createElement(View, { key: item.id, style: { backgroundColor: state.theme.colors.card, borderRadius: 16, padding: 16, marginBottom: 12, flexDirection: 'row', alignItems: 'center', shadowColor: '#000', shadowOffset: { width: 0, height: 1 }, shadowOpacity: 0.06, shadowRadius: 4, elevation: 2 }, componentId: 'member-item-' + idx },
        React.createElement(View, { style: { width: 48, height: 48, borderRadius: 24, backgroundColor: color, alignItems: 'center', justifyContent: 'center', marginRight: 14 } },
          React.createElement(Text, { style: { color: '#FFFFFF', fontSize: 20, fontWeight: '800' } }, (item.display_name || '?').charAt(0).toUpperCase())
        ),
        React.createElement(View, { style: { flex: 1 } },
          React.createElement(View, { style: { flexDirection: 'row', alignItems: 'center' } },
            React.createElement(Text, { style: { fontSize: 16, fontWeight: '700', color: state.theme.colors.textPrimary } }, item.display_name),
            item.isCurrentUser
              ? React.createElement(View, { style: { backgroundColor: primaryColor + '20', borderRadius: 6, paddingHorizontal: 8, paddingVertical: 2, marginLeft: 8 } },
                  React.createElement(Text, { style: { color: primaryColor, fontSize: 11, fontWeight: '700' } }, 'YOU')
                )
              : null
          ),
          React.createElement(Text, { style: { fontSize: 12, color: state.theme.colors.textSecondary, marginTop: 2 } }, item.role || 'member'),
          loc
            ? React.createElement(View, { style: { flexDirection: 'row', alignItems: 'center', marginTop: 4 } },
                React.createElement(View, { style: { width: 7, height: 7, borderRadius: 4, backgroundColor: successColor, marginRight: 5 } }),
                React.createElement(Text, { style: { fontSize: 11, color: successColor, fontWeight: '500' } }, 'Located · ' + formatTime(loc.last_updated_at))
              )
            : React.createElement(View, { style: { flexDirection: 'row', alignItems: 'center', marginTop: 4 } },
                React.createElement(View, { style: { width: 7, height: 7, borderRadius: 4, backgroundColor: state.theme.colors.textSecondary + '50', marginRight: 5 } }),
                React.createElement(Text, { style: { fontSize: 11, color: state.theme.colors.textSecondary } }, 'No location yet')
              )
        ),
        !item.isCurrentUser
          ? React.createElement(TouchableOpacity, {
              onPress: function() { handleDeleteMember(item.id, item.display_name); },
              style: { padding: 8 },
              componentId: 'delete-member-' + idx
            },
              React.createElement(Ionicons, { name: 'trash-outline', size: 20, color: errorColor })
            )
          : null
      );
    };

    return React.createElement(View, { style: { flex: 1, backgroundColor: state.theme.colors.background }, componentId: 'members-screen' },
      React.createElement(StatusBar, { barStyle: 'light-content', backgroundColor: primaryColor }),
      React.createElement(View, { style: { height: HEADER_HEIGHT + insets.top, paddingTop: insets.top, backgroundColor: primaryColor, flexDirection: 'row', alignItems: 'center', paddingHorizontal: 16, shadowColor: '#000', shadowOffset: { width: 0, height: 2 }, shadowOpacity: 0.15, shadowRadius: 4, elevation: 6 }, componentId: 'members-header' },
        React.createElement(View, { style: { flexDirection: 'row', alignItems: 'center', flex: 1 } },
          React.createElement(Ionicons, { name: 'people', size: 22, color: '#FFFFFF' }),
          React.createElement(Text, { style: { color: '#FFFFFF', fontSize: 20, fontWeight: '800', marginLeft: 8 } }, 'Family')
        ),
        React.createElement(TouchableOpacity, {
          onPress: function() { state.setShowAdd(true); },
          style: { backgroundColor: 'rgba(255,255,255,0.2)', borderRadius: 10, padding: 8, flexDirection: 'row', alignItems: 'center' },
          componentId: 'add-member-btn'
        },
          React.createElement(Ionicons, { name: 'add', size: 20, color: '#FFFFFF' }),
          React.createElement(Text, { style: { color: '#FFFFFF', fontSize: 13, fontWeight: '600', marginLeft: 4 } }, 'Add')
        )
      ),
      React.createElement(ScrollView, {
        style: { flex: 1 },
        contentContainerStyle: { padding: 16, paddingBottom: scrollBottomPadding },
        showsVerticalScrollIndicator: false,
      },
        React.createElement(View, { style: { backgroundColor: primaryColor + '12', borderRadius: 16, padding: 16, marginBottom: 20, flexDirection: 'row', alignItems: 'center' }, componentId: 'info-card' },
          React.createElement(View, { style: { width: 40, height: 40, borderRadius: 20, backgroundColor: primaryColor + '25', alignItems: 'center', justifyContent: 'center', marginRight: 12 } },
            React.createElement(Ionicons, { name: 'timer-outline', size: 22, color: primaryColor })
          ),
          React.createElement(View, { style: { flex: 1 } },
            React.createElement(Text, { style: { fontSize: 13, fontWeight: '700', color: primaryColor } }, 'Auto-sync Active'),
            React.createElement(Text, { style: { fontSize: 12, color: textSecondary, marginTop: 2 } }, 'Your location updates every 5 minutes automatically')
          )
        ),
        React.createElement(Text, { style: { fontSize: 13, fontWeight: '700', color: state.theme.colors.textSecondary, marginBottom: 12, letterSpacing: 0.5 }, componentId: 'members-section-title' }, 'FAMILY MEMBERS (' + allDisplayMembers.length + ')'),
        state.membersLoading
          ? React.createElement(ActivityIndicator, { color: primaryColor, style: { marginTop: 20 }, componentId: 'members-loading' })
          : allDisplayMembers.length === 0
            ? React.createElement(View, { style: { alignItems: 'center', marginTop: 40 }, componentId: 'empty-state' },
                React.createElement(View, { style: { width: 72, height: 72, borderRadius: 36, backgroundColor: primaryColor + '15', alignItems: 'center', justifyContent: 'center', marginBottom: 16 } },
                  React.createElement(Ionicons, { name: 'people-outline', size: 36, color: primaryColor })
                ),
                React.createElement(Text, { style: { fontSize: 17, fontWeight: '700', color: state.theme.colors.textPrimary } }, 'No members yet'),
                React.createElement(Text, { style: { fontSize: 14, color: state.theme.colors.textSecondary, textAlign: 'center', marginTop: 6 } }, 'Add family members to start tracking their locations')
              )
            : allDisplayMembers.map(function(m, idx) { return renderMemberItem(m, idx); })
      ),
      React.createElement(AddMemberModal, {
        visible: state.showAdd,
        onClose: function() { state.setShowAdd(false); },
        onAdd: handleAddMember
      })
    );
  };
  // @end:MembersScreen

  // @section:TabNavigator @depends:[MapScreen,MembersScreen,navigation-setup]
  var TabNavigator = function() {
    var insets = useSafeAreaInsets();
    return React.createElement(View, { style: { flex: 1, width: '100%', height: '100%', overflow: 'hidden' } },
      React.createElement(Tab.Navigator, {
        screenOptions: {
          headerShown: false,
          tabBarStyle: {
            position: 'absolute',
            bottom: 0,
            height: Platform.OS === 'web' ? TAB_MENU_HEIGHT : TAB_MENU_HEIGHT + insets.bottom,
            paddingBottom: 0,
            borderTopWidth: 0,
            backgroundColor: cardColor,
            shadowColor: '#000',
            shadowOffset: { width: 0, height: -2 },
            shadowOpacity: 0.08,
            shadowRadius: 8,
            elevation: 10,
          },
          tabBarItemStyle: { padding: 0 },
          tabBarActiveTintColor: primaryColor,
          tabBarInactiveTintColor: textSecondary,
          tabBarLabelStyle: { fontSize: 11, fontWeight: '600', marginBottom: 2 },
        }
      },
        React.createElement(Tab.Screen, {
          name: 'Map',
          component: MapScreen,
          options: {
            tabBarLabel: 'Map',
            tabBarIcon: function(p) { return React.createElement(Ionicons, { name: p.focused ? 'map' : 'map-outline', size: 24, color: p.color }); }
          }
        }),
        React.createElement(Tab.Screen, {
          name: 'Family',
          component: MembersScreen,
          options: {
            tabBarLabel: 'Family',
            tabBarIcon: function(p) { return React.createElement(Ionicons, { name: p.focused ? 'people' : 'people-outline', size: 24, color: p.color }); }
          }
        })
      )
    );
  };
  // @end:TabNavigator

  // @section:styles @depends:[theme]
  var styles = StyleSheet.create({
    container: {
      flex: 1,
    },
  });
  // @end:styles

  // @section:return @depends:[ThemeProvider,TabNavigator]
  return React.createElement(ThemeProvider, null,
    React.createElement(View, { style: { flex: 1, width: '100%', height: '100%' } },
      React.createElement(TabNavigator)
    )
  );
  // @end:return
};
return ComponentFunction;# ShubanTrack
